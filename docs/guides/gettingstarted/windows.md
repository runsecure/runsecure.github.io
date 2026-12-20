---
title: Getting started on Windows
sidebar_label: Windows
sidebar_position: 1
description: Install HkdfGuard on Windows, provision a TPM-backed key for your service, and wrap your first data encryption key.
---

# Getting started on Windows

This guide takes one Windows machine from nothing to a working setup:

- the HkdfGuard native library installed;
- a TPM-backed key (KEK) provisioned for your service;
- a first key file your application can read.

New to HkdfGuard? Read the [overview](index.md) first.

:::note Pre-release
Versions `0.9.x` are for pre-release testing. The commands below use `0.9.0`. Substitute the
version you download.
:::

## Requirements

- **64-bit Windows**, x64 or ARM64: Windows 10 or 11, or Windows Server.
- **Administrator rights**, to install and to provision each service's key.
- **A TPM**, ideally. Without one, keys are kept by the Microsoft Software Key Storage Provider
  instead, unless policy requires a TPM (see [Choose where keys are kept](#choose-where-keys-are-kept)).
  To check for one, run `Get-Tpm` in an elevated PowerShell.

Pick the MSI that matches the architecture of the **applications** that will load the
library, not just the machine. An x64 process can't load the ARM64 library, and an ARM64
process can't load the x64 one. 32-bit processes aren't supported.

## What gets installed

| File | Used by | Purpose |
|---|---|---|
| `C:\Program Files\HkdfGuard\v1\HkdfGuard.dll` | Applications | Wraps and unwraps keys. Applications load it at runtime. |
| `C:\Program Files\HkdfGuard\v1\hkdfguard.exe` | Administrators and deployers | Provisions keys, wraps keys into key files, reports and retires keys. |

The installer also:

- records the folder in the registry, at `HKLM\Software\hkdfguard-native-windows`, value
  `InstallPath`;
- registers the event log source `hkdfguard-native-windows`;
- creates two local groups, `HkdfGuardUsers` (applications) and `HkdfGuardDeployers`
  (accounts that write key files).

The folder inherits the Program Files permissions, so only Administrators, SYSTEM and
TrustedInstaller can change it. The location can't be changed.

## 1. Download and verify

Download the MSI and its `.sha256` file from the
[Releases page](https://github.com/runsecure/hkdfguard-native-windows/releases):

- `hkdfguard-native-windows-0.9.0-win-x64.msi` for x64;
- `hkdfguard-native-windows-0.9.0-win-arm64.msi` for ARM64.

Before you install, check the signature and the checksum:

```powershell
$msi = ".\hkdfguard-native-windows-0.9.0-win-x64.msi"

# Status must be "Valid", and TimeStamperCertificate must not be empty.
Get-AuthenticodeSignature $msi | Format-List Status, SignerCertificate, TimeStamperCertificate

# The two values must match.
(Get-FileHash $msi -Algorithm SHA256).Hash.ToLower()
Get-Content "$msi.sha256"
```

If you have the [GitHub CLI](https://cli.github.com), also check the build provenance. This
proves the MSI was built by the project's release workflow:

```powershell
gh attestation verify $msi --repo runsecure/hkdfguard-native-windows
```

:::warning
MSIs from a CI run's "Artifacts" section are **unsigned** and for testing only. Don't deploy
them.
:::

## 2. Install

Double-click the MSI and accept the UAC prompt. Or, from an elevated prompt, install silently:

```powershell
msiexec /i hkdfguard-native-windows-0.9.0-win-x64.msi /qn /l*v install.log
```

The silent command works unchanged in Intune, Configuration Manager or Group Policy. Exit code
`0` means success, and `3010` means success with a restart needed.

Check the install:

```powershell
Get-ItemProperty HKLM:\Software\hkdfguard-native-windows | Select-Object InstallPath
Get-ChildItem "C:\Program Files\HkdfGuard\v1"
net localgroup HkdfGuardUsers
net localgroup HkdfGuardDeployers
& "C:\Program Files\HkdfGuard\v1\hkdfguard.exe" --help
```

## 3. Decide who can use the key

**Do this before you provision.** A key's access list is fixed when the key is created.
Adding a group to the policy later doesn't change keys that already exist.

Windows runs the **production** security model unless an administrator changes it. It has
three roles:

| Role | Can | Who |
|---|---|---|
| **Security admin** | Provision and retire keys | A local administrator, from an elevated prompt |
| **Deployer** | Wrap keys into key files | A member of `HkdfGuardDeployers`. Shouldn't also be a local administrator, or the separation exists only on paper. |
| **Application** | Unwrap key files, and wrap and unwrap keys in memory. Can't write a key file its own service would trust. | The service's account, a member of `HkdfGuardUsers` |

Add your service's account and your deployment account to the groups:

```powershell
net localgroup HkdfGuardUsers "NT SERVICE\MyAppService" /add
net localgroup HkdfGuardDeployers "CONTOSO\deploy-agent" /add
```

- **Add accounts directly to `HkdfGuardDeployers`.** Only user and service accounts added
  directly count. A group added to it, and that group's members, are ignored, so adding a
  broad group can never make everyone a deployer.
- **Restart the service after changing its groups.** A running service only picks up new
  group membership when it restarts. A signed-in user must sign out and in again.
- **Never delete and recreate these groups.** A recreated group gets a new SID, and its
  members silently lose access to every key created before.

:::tip Developer machines
On a development machine, where one account does everything, set the developer model.
Under it, the library also trusts key files that the reading account wrote itself:

```powershell
reg add HKLM\Software\Policies\HkdfGuard /v SecurityModel /t REG_DWORD /d 1 /f
```

Never set this on a production machine. Each process that reads a key file under the
developer model logs event 1005.
:::

### Choose where keys are kept

By default, keys go in the TPM when one is available, and in the software key store
otherwise. To require a TPM, set `KeyStoragePolicy` to `1` **before** provisioning:

```powershell
reg add HKLM\Software\Policies\HkdfGuard /v KeyStoragePolicy /t REG_DWORD /d 1 /f
```

| Value | Behavior |
|---|---|
| absent or `0` | Use the TPM if available, otherwise the software key store |
| `1` | TPM only. Fails rather than falling back. |
| `2` | Software key store only |

This setting also decides where an existing key is *looked for*. Changing it after keys exist
can make them unreachable. Any value other than `0`, `1` or `2` makes every call fail.

### Choose the cryptography

By default, every key is **post-quantum**: payload version 2, whose KEK is a symmetric
HMAC-SHA-256 key (an HMAC key in the TPM, or an SP 800-108 key in the software key store), with no
public key for a quantum computer to break. See [Windows key wrapper](../cryptography/windows.md)
for the construction. Leave it that way unless you have a reason not to.

`ClassicalMode` set to `1` selects payload version 1 instead, the classical ECDH P-256 KEK. Use it
only for a machine whose TPM can't create the HMAC key and that must keep its keys in the TPM, or
one that must keep reading key files wrapped by a release before version 2.

```powershell
reg add HKLM\Software\Policies\HkdfGuard /v ClassicalMode /t REG_DWORD /d 1 /f   # classical only
```

| Value | Payload version | KEK |
|---|---|---|
| absent or `0` | **2, post-quantum** (the default) | HMAC-SHA-256 key, in the TPM or the software key store |
| `1` | 1, classical | ECDH P-256 key, in the TPM or the software key store |

**Set it before provisioning, and leave it.** A machine uses exactly one version, for every key
and key file. Unwrap refuses a key file of the other version before it opens any key, and nothing
falls back from one version to the other. Changing the setting later makes every existing key
file unreadable until it is changed back. Any value other than `0` or `1` makes every call fail.

:::warning Upgrading from a release before version 2
Key files wrapped before version 2 existed are version 1. Before upgrading such a machine, set
`ClassicalMode` to `1`, or plan to provision again and wrap every DEK again after the upgrade.
:::

In production, set these values through Group Policy, Intune or Configuration Manager. The
installer never sets any policy.

## 4. Provision the key

From an **elevated** PowerShell, once per service:

```powershell
& "C:\Program Files\HkdfGuard\v1\hkdfguard.exe" provision --service-name com.example.myapp
```

`provision` creates the key if it is missing. If it already exists, `provision` checks its
properties and access list and changes nothing, so it is safe to run on every deployment. It
takes about two seconds: setup calls are deliberately slowed so a misbehaving program can't
hammer the TPM.

It prints the key's **fingerprint**, 64 hex characters. **Record it** with your deployment
records:

- `retire` requires it before it will delete the key;
- if a later `provision` prints a different fingerprint, the key under that name has been
  replaced. Investigate before wrapping anything new.

Check the key at any time, from any account that can use it:

```powershell
& "C:\Program Files\HkdfGuard\v1\hkdfguard.exe" status --service-name com.example.myapp
```

`status` reports the following, and changes nothing:

- whether the key is `present`, `absent`, `corrupt` or `unusable`;
- whether the TPM or the software key store holds it;
- its fingerprint;
- the security model in force;
- whether your account may write key files.

## 5. Prepare a folder for key files

The library only reads a key file from a folder that no untrusted account can change. That
rules out more places than you might expect:

- **`C:\ProgramData` and everything under it.** It lets Users create files and folders, so a
  key file anywhere below it is refused, whatever the permissions of its own folder.
- **`C:\Windows\Temp`**, for the same reason.
- **A folder created directly under `C:\` with default permissions.** It inherits
  `Authenticated Users: Modify`.
- **Network drives, mapped or `SUBST` drives, symbolic links and junctions.** Also OneDrive or
  Dropbox placeholders and deduplicated volumes.
- **Paths that use an 8.3 short name**, such as `PROGRA~1`. Spell every folder in full.

Use a folder of its own directly under the drive root, with inherited permissions removed.
From an elevated prompt:

```powershell
New-Item -ItemType Directory -Force C:\HkdfGuardKeys\myapp | Out-Null

# Remove inherited permissions. Grant SYSTEM and Administrators full control,
# deployers Modify (to write key files) and Users read.
icacls C:\HkdfGuardKeys /inheritance:r /grant:r "*S-1-5-18:(OI)(CI)F" "*S-1-5-32-544:(OI)(CI)F" "*S-1-5-32-545:(OI)(CI)RX" "HkdfGuardDeployers:(OI)(CI)M"
icacls C:\HkdfGuardKeys /setowner "*S-1-5-32-544" /T

# Check: SYSTEM, Administrators, Users (RX) and HkdfGuardDeployers (M), none inherited from C:\.
icacls C:\HkdfGuardKeys
```

The SIDs make the commands work in any display language. `S-1-5-18` is SYSTEM,
`S-1-5-32-544` is Administrators, and `S-1-5-32-545` is Users.

Then create a local group for the account that will read the key file. Its only member
should be the service's account:

```powershell
net localgroup App_MyApp /add
net localgroup App_MyApp "NT SERVICE\MyAppService" /add
```

`wrap` never creates a missing folder, and it checks all of this before it reads the DEK. If
it refuses a folder, its message names the folder and the account, and prints the `icacls`
commands that fix it.

## 6. Wrap a DEK into a key file

Run `wrap` as a **deployer**, a member of `HkdfGuardDeployers`, or as an elevated
administrator. Under the production model, any other account is refused before anything is
written. `wrap` reads the DEK as base64 from standard input, so the key never appears on a
command line:

```powershell
$exe = "C:\Program Files\HkdfGuard\v1\hkdfguard.exe"

# Generate a random 32-byte DEK and wrap it.
$dek = New-Object byte[] 32
[System.Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($dek)
try {
    [Convert]::ToBase64String($dek) | & $exe wrap `
        --key-file-path C:\HkdfGuardKeys\myapp\myapp.v1.key `
        --service-name com.example.myapp --dek-stdin --group App_MyApp
} finally {
    [Array]::Clear($dek, 0, $dek.Length)
}
```

- The key file is always 132 bytes. Its access list lets its owner read and write it, and
  gives `--group` read access.
- `--force` replaces an existing key file.
- `wrap` uses an existing key and never creates one. If the service isn't provisioned, it fails
  and tells you to run `provision`.

:::warning Where the DEK comes from
This example makes a new DEK only to show the steps. In a real deployment, the DEK comes from
your release pipeline: it is the key your pipeline encrypted the application's secrets with.
For example, the language libraries' pipeline data protector generates one in memory. Pass
it to `wrap` straight from a byte buffer you can zero afterwards. A PowerShell string, like the
base64 text above, can't be cleared from memory.
:::

Protect the key file. Anyone who can replace it can put back an older key file for the same
service, and it would still unwrap.

## 7. Use the key from your application

Your application unwraps the key file through `HkdfGuard.dll`. The tool has no unwrap command.

**With an HkdfGuard language library** (.NET, Java, Go, Node or Python), configure the
following, and the library does the rest:

- the service name, `com.example.myapp`;
- the key file's full path, `C:\HkdfGuardKeys\myapp\myapp.v1.key`.

It loads `HkdfGuard.dll` from the install location and verifies its signature first.

**Calling the C API directly**, load the DLL by its full path, read from the registry. Never
load it by bare file name, which lets Windows search other folders:

```csharp
using var hklm = RegistryKey.OpenBaseKey(RegistryHive.LocalMachine, RegistryView.Registry64);
using var key = hklm.OpenSubKey(@"Software\hkdfguard-native-windows")
    ?? throw new InvalidOperationException("hkdfguard-native-windows is not installed");
string dir = (string)key.GetValue("InstallPath")!;
IntPtr lib = NativeLibrary.Load(Path.Combine(dir, "HkdfGuard.dll"));
```

Then:

1. Call `hkdfguard_open_file` to read the key file.
2. Call `hkdfguard_unwrap_dek` with the service name to recover the 32-byte DEK.

Do both once at startup, and zero the DEK when you're done.

Always configure the key file's **full long path**. If you build it from `%TEMP%` or another
environment variable, expand it with `GetLongPathNameW` first. Windows can set those variables
with 8.3 short names, and the library refuses a path that contains one.

The application's account needs to be in `HkdfGuardUsers` (to use the key), and to be able to
read the key file (through `--group`).

## 8. Encrypt and decrypt secrets from the command line

The key file is all you need to encrypt your application's secrets, such as a database
password or an API key, from a prompt, and to read them back. Both directions go through
the library with the key file, so the DEK never leaves `HkdfGuard.dll`:

- **Decrypt** with `hkdfguard.exe decrypt`, which is built into the tool.
- **Encrypt** with the library's `hkdfguard_encrypt` function. The tool has no `encrypt`
  command, so a short PowerShell script, below, calls the function for you. It works from
  PowerShell and from cmd.

Each value is AES-256-GCM, bound to a **secret name** such as `Database:Password`: it
decrypts only under the name it was encrypted with. This is the format the .NET, Java, Go,
Node and Python libraries read, so they can use these values too. In their configuration,
a value is written `enc::v1::` followed by the value, where `v1` is the key's version.

Run both as an account that can use the key and read the key file: the deployer who ran
`wrap`, which owns the key file, or an account in `HkdfGuardUsers` that is in the key file's
`--group`. Neither needs an elevated prompt.

### Save the encrypt helper

Save this script as `hkdfguard-encrypt.ps1`. It runs in Windows PowerShell 5.1, which every
supported Windows includes, and in PowerShell 7.

```powershell
# hkdfguard-encrypt.ps1: encrypt one secret under the DEK in an HkdfGuard key file.
#
# Calls HkdfGuard.dll's hkdfguard_encrypt, so the DEK never leaves the library.
# Reads the secret from standard input (one trailing newline ignored), or prompts
# for it when standard input is the console. Prints the encrypted value: bare
# base64, as `hkdfguard.exe decrypt` reads it. Run it in a process of its own,
# with powershell -File, never dot-sourced into a shell you keep open.
param(
    [Parameter(Mandatory)][string]$KeyFilePath,
    [Parameter(Mandatory)][string]$ServiceName,
    [Parameter(Mandatory)][string]$SecretName,
    [ValidateSet('aesgcm256', 'chachapoly')][string]$Algorithm = 'aesgcm256',
    [ValidateSet('configuration', 'cache')][string]$Purpose = 'configuration'
)
$ErrorActionPreference = 'Stop'

# Load HkdfGuard.dll only by the full path the installer recorded, and only if its signature is valid.
$dir = (Get-ItemProperty -LiteralPath 'HKLM:\Software\hkdfguard-native-windows').InstallPath
$dll = Join-Path $dir 'HkdfGuard.dll'
$signature = Get-AuthenticodeSignature -LiteralPath $dll
if ($signature.Status -ne 'Valid') { throw "HkdfGuard.dll's signature is $($signature.Status)" }
Add-Type -TypeDefinition @"
using System.Runtime.InteropServices;
public static class HkdfGuardNative {
    [DllImport(@"$dll", CallingConvention = CallingConvention.Cdecl)]
    public static extern int hkdfguard_harden_process();
    [DllImport(@"$dll", CallingConvention = CallingConvention.Cdecl)]
    public static extern int hkdfguard_encrypt(byte[] service, byte[] keyFilePath, int algorithm,
        byte[] aad, int aadLen, byte[] plaintext, int plaintextLen, byte[] output, ref int outputLen);
}
"@
if ([HkdfGuardNative]::hkdfguard_harden_process() -ne 0) { throw 'hkdfguard_harden_process failed' }

if ([Console]::IsInputRedirected) {
    $buffer = New-Object IO.MemoryStream
    [Console]::OpenStandardInput().CopyTo($buffer)
    $secret = $buffer.ToArray()
    [Array]::Clear($buffer.GetBuffer(), 0, [int]$buffer.Length)
    $length = $secret.Length
    if ($length -gt 0 -and $secret[$length - 1] -eq 10) {
        $length--
        if ($length -gt 0 -and $secret[$length - 1] -eq 13) { $length-- }
    }
} else {
    # Prompt on stderr and read keys directly, so stdout carries only the value.
    [Console]::Error.Write('Secret: ')
    $chars = New-Object char[] 4096
    $count = 0
    while (($key = [Console]::ReadKey($true)).Key -ne [ConsoleKey]::Enter) {
        if ($key.Key -eq [ConsoleKey]::Backspace) {
            if ($count -gt 0) { $count-- }
        } elseif ($key.KeyChar -ne [char]0 -and $count -lt $chars.Length) {
            $chars[$count] = $key.KeyChar
            $count++
        }
    }
    [Console]::Error.WriteLine()
    $secret = [Text.Encoding]::UTF8.GetBytes($chars, 0, $count)
    [Array]::Clear($chars, 0, $chars.Length)
    $length = $secret.Length
}
if ($length -eq 0) { throw 'the secret is empty' }

# The AAD the language libraries bind: a prefix, then the name with only ASCII a-z upper-cased.
$name = [regex]::Replace($SecretName, '[a-z]', { param($m) $m.Value.ToUpperInvariant() })
$prefix = @{ configuration = 'HkdfGuard.EncryptedConfiguration:'; cache = 'HkdfGuard.Cache:' }[$Purpose]
$aad = [Text.Encoding]::UTF8.GetBytes($prefix + $name)

[int]$capacity = 4 * [Math]::Floor(($length + 28 + 2) / 3) + 1
$out = New-Object byte[] $capacity
[int]$outLen = $capacity
try {
    $rc = [HkdfGuardNative]::hkdfguard_encrypt(
        [Text.Encoding]::UTF8.GetBytes($ServiceName + "`0"),
        [Text.Encoding]::UTF8.GetBytes($KeyFilePath + "`0"),
        @{ aesgcm256 = 1; chachapoly = 2 }[$Algorithm],
        $aad, $aad.Length, $secret, $length, $out, [ref]$outLen)
} finally {
    [Array]::Clear($secret, 0, $secret.Length)
}
if ($rc -ne 0) { throw "hkdfguard_encrypt returned $rc" }
[Text.Encoding]::ASCII.GetString($out, 0, $outLen)
```

From an elevated prompt, put it in a folder under Program Files, where only administrators
can change it:

```powershell
New-Item -ItemType Directory -Force "$env:ProgramFiles\HkdfGuardTools" | Out-Null
Copy-Item .\hkdfguard-encrypt.ps1 "$env:ProgramFiles\HkdfGuardTools\"
```

The script checks `HkdfGuard.dll`'s signature before loading it, and calls
`hkdfguard_harden_process` before reading the secret. It takes the secret from standard input,
or prompts for it without echo, and never from the command line, where other processes and
your command history could read it.

**Always run it with `powershell -File`**, in a process of its own, as below. Once a process
has used a key file, the library keeps it open, and stays loaded, until that process exits:
don't leave it in a shell you keep open. The commands below pass
`-ExecutionPolicy RemoteSigned`, which lets that one process run a local script under the
default policy of Windows client editions. If Group Policy sets the execution policy, sign the
script instead.

### Encrypt a secret

Give the key file, the service, and the secret name. The script prompts for the secret and
prints the encrypted value; keep the value wherever is convenient, since it is useless without
the key.

**PowerShell:**

```powershell
$encrypt = "$env:ProgramFiles\HkdfGuardTools\hkdfguard-encrypt.ps1"

powershell -NoProfile -ExecutionPolicy RemoteSigned -File $encrypt `
    -KeyFilePath C:\HkdfGuardKeys\myapp\myapp.v1.key -ServiceName com.example.myapp `
    -SecretName Database:Password | Set-Content -Encoding ascii db-password.enc
```

Write the value with `Set-Content -Encoding ascii`, not `>`: in Windows PowerShell 5.1, `>`
writes UTF-16, which `decrypt --value-file` refuses.

**cmd:**

```bat
set "ENCRYPT=%ProgramFiles%\HkdfGuardTools\hkdfguard-encrypt.ps1"

powershell -NoProfile -ExecutionPolicy RemoteSigned -File "%ENCRYPT%" ^
    -KeyFilePath C:\HkdfGuardKeys\myapp\myapp.v1.key -ServiceName com.example.myapp ^
    -SecretName Database:Password > db-password.enc
```

```text
Secret:
```

Or pipe the secret from the program that holds it, for example Azure Key Vault. In cmd:

```bat
az keyvault secret show --vault-name myvault --name db-password --query value -o tsv | ^
    powershell -NoProfile -ExecutionPolicy RemoteSigned -File "%ENCRYPT%" ^
    -KeyFilePath C:\HkdfGuardKeys\myapp\myapp.v1.key -ServiceName com.example.myapp ^
    -SecretName Database:Password > db-password.enc
```

The same pipe works in PowerShell. Windows PowerShell 5.1 sends text to a program in ASCII,
though, so for a secret with other characters, set
`$OutputEncoding = [Text.UTF8Encoding]::new($false)` first.

- `-Algorithm chachapoly` encrypts with ChaCha20-Poly1305 instead of AES-256-GCM. Decrypt must
  name the same algorithm. The language libraries' values are AES-256-GCM, so keep the default,
  `aesgcm256`, for anything they read.
- `-Purpose cache` binds the value as the libraries' caches do, rather than as configuration.
- Each run encrypts with a fresh random nonce, so the same secret gives a different value each
  time. Both decrypt.

### Decrypt a secret

`hkdfguard.exe decrypt` takes the same key file, service and secret name, plus the algorithm,
and prints the plaintext.

**PowerShell:**

```powershell
$exe = "C:\Program Files\HkdfGuard\v1\hkdfguard.exe"

& $exe decrypt -kf C:\HkdfGuardKeys\myapp\myapp.v1.key -sn com.example.myapp `
    -alg aesgcm256 -sid Database:Password --value-file db-password.enc
```

**cmd:**

```bat
set "HG=C:\Program Files\HkdfGuard\v1\hkdfguard.exe"

"%HG%" decrypt -kf C:\HkdfGuardKeys\myapp\myapp.v1.key -sn com.example.myapp ^
    -alg aesgcm256 -sid Database:Password --value-file db-password.enc
```

```text
correct horse battery staple
```

A value copied from a language library's configuration, such as `appsettings.json`, starts
with `enc::v1::`. `decrypt` takes the bare value, so strip the prefix first.

**PowerShell:**

```powershell
$value = 'enc::v1::7XY+OHsBr2Z+fy914SXNke2CR+29ObugvN7YX/5w4rNd/aQBhSu5vVg8ZKYYiX/DCr2Dv5TEWy4='
& $exe decrypt -kf C:\HkdfGuardKeys\myapp\myapp.v1.key -sn com.example.myapp `
    -alg aesgcm256 -sid Database:Password -v ($value -replace '^enc::v\d+::', '')
```

**cmd:**

```bat
set "VALUE=enc::v1::7XY+OHsBr2Z+fy914SXNke2CR+29ObugvN7YX/5w4rNd/aQBhSu5vVg8ZKYYiX/DCr2Dv5TEWy4="
"%HG%" decrypt -kf C:\HkdfGuardKeys\myapp\myapp.v1.key -sn com.example.myapp ^
    -alg aesgcm256 -sid Database:Password -v "%VALUE:enc::v1::=%"
```

To hand the secret to another program, pipe `--raw`, the exact bytes with no newline, straight
into it, rather than through a variable. A variable, and above all an environment variable,
passes the secret on to every program started from that prompt. cmd pipes the bytes unchanged:

```bat
"%HG%" decrypt -kf C:\HkdfGuardKeys\myapp\myapp.v1.key -sn com.example.myapp ^
    -alg aesgcm256 -sid Database:Password --value-file db-password.enc --raw | ^
    myapp-migrate.exe --password-stdin
```

PowerShell 7.4 and later pipe bytes between two programs unchanged too. Windows PowerShell 5.1
doesn't: it decodes them as text and adds a newline. There, run the pipe through cmd, with
`cmd /c`.

- `--value-stdin` reads the value from standard input instead.
- `--base64` prints the plaintext as base64, for a binary secret. The default text output
  refuses a plaintext that isn't UTF-8, or that holds control characters when printing to the
  console.
- A wrong key file, service, secret name, algorithm or purpose, or an altered value, fails
  with `HKDFGUARD_ERR_CIPHERTEXT_AUTH_FAILED` and prints nothing. Secret names match with
  ASCII letters in any case: `database:password` decrypts a value encrypted as
  `Database:Password`.

Every use is in the Application log: event 1008 when a process first opens the key file, and
2011 when a value fails to authenticate.

## Monitor it

Every key operation is logged to the Windows **Application** log, source
`hkdfguard-native-windows`:

```powershell
Get-WinEvent -LogName Application -FilterXPath "*[System[Provider[@Name='hkdfguard-native-windows']]]" -MaxEvents 50 |
    Format-Table TimeCreated, Id, LevelDisplayName, UserId, Message -Wrap
```

Good events to alert on:

| ID | Meaning |
|---|---|
| 1001 | A key went to the software key store because the TPM couldn't be used. It isn't hardware-protected. |
| 1004 | A key was retired. |
| 1005 | A process read a key file under the developer model. Investigate on any production machine. |
| 2002 | An existing key has an access list this library would never create. Investigate. |
| 2003 | Unwrap rejected a tampered, corrupted or misdirected key file, or one of the payload version this machine doesn't use. |
| 2006 | Something asked the library to read a file that looks like a plaintext key. Treat that key as exposed. |
| 2008 | Post-quantum payload version 2 is unavailable: the TPM can't be used for it, and policy rules out the software key store. The event names the reason and the fixes. |

Any local user can write to the Application log, so forward these events to your SIEM rather
than treating them as tamper-proof evidence.

## Retire a key

:::danger
Retiring a key deletes it, and **every DEK wrapped under it becomes permanently
unrecoverable.**
:::

Retire a key only after every application has moved to a new, versioned service name, and no
key file wrapped under the old one is still needed. From an elevated prompt:

```powershell
& "C:\Program Files\HkdfGuard\v1\hkdfguard.exe" retire --service-name com.example.myapp --fingerprint 3f1c...e09a
```

Pass the full 64-character fingerprint. `retire` deletes nothing unless it matches.
Applications can't delete a key: the library has no delete function.

## Troubleshooting

`hkdfguard.exe` exits `0` on success, `1` when the operation failed and `2` for a usage error.
On failure, it prints an `error:` line.

| Message contains | Likely cause | Fix |
|---|---|---|
| `no KEK is provisioned for this service` | `wrap` ran before `provision`, or the service name differs | Run `provision` elevated, with the same service name |
| `this account is not authorized to use it` | `provision` wasn't elevated, or the account isn't in a group on the key's access list | Run `provision` elevated. For `wrap` or unwrap, add the account to `HkdfGuardUsers` and restart the service. |
| `this account may not persist key files` | `wrap` ran as an account that isn't a deployer or an elevated administrator | Add the account to `HkdfGuardDeployers`, then sign in again |
| `hkdfguard_open_file would refuse to read a key file there` | The key folder can be changed by another account, for example anywhere under `C:\ProgramData` | Prepare a folder as in [step 5](#5-prepare-a-folder-for-key-files) |
| `KEK provider/key open or create failed` | Under `RequireTpm`, there is no usable TPM | Check `Get-Tpm`, and event 2005 for details |
| `invalid machine policy` | `KeyStoragePolicy`, `ClassicalMode` or `SecurityModel` has an invalid value | Correct or remove the value |
| Status **-13** (`PAYLOAD_VERSION_REFUSED`) | The key file's payload version isn't the one `ClassicalMode` selects: often a version 1 key file after an upgrade | Set `ClassicalMode` back to the version the key files were wrapped under, or provision and wrap them again |
| Status **-3** with event 2008 | The TPM can't create the post-quantum HMAC key, and `KeyStoragePolicy` is `RequireTpm` | Follow the event's text: fix the TPM, allow the software key store, or set `ClassicalMode` to `1` before provisioning |
| `service name is missing or malformed` | The name breaks the service-name rules | Use ASCII letters, digits and dots only |
| `HKDFGUARD_ERR_CIPHERTEXT_AUTH_FAILED` | `decrypt` was given a different key file, service, secret name, algorithm or purpose from the one the value was encrypted with, or the value was altered | Use the ones it was encrypted with |
| `hkdfguard_encrypt returned -18` | The account running `hkdfguard-encrypt.ps1` isn't in a group on the key's access list | Run it as the deployer, or add the account to `HkdfGuardUsers` and sign in again |
| `running scripts is disabled on this system` | The execution policy blocks `hkdfguard-encrypt.ps1` | Run it with `-ExecutionPolicy RemoteSigned`, as shown, or sign it if Group Policy sets the policy |

If an application reports status **-39** (`FILE_UNTRUSTED`), the library refused the key
file's path or its folder. Common causes:

- the path uses a short name or a link;
- the file is on a network drive;
- the file is in a folder another account can change.

Move the file to a folder prepared as in [step 5](#5-prepare-a-folder-for-key-files), and
wrap it again there.

An application that can't load the DLL usually has an architecture mismatch, or is loading it
by bare file name instead of from `InstallPath`.

## Next steps

- The [Installation and Administration Guide](https://github.com/runsecure/hkdfguard-native-windows/blob/main/docs/admin-guide.md)
  covers the rest:
  - every policy setting, including `KeyUseGroups`, `DeployerGroups`, `AuditUnwrapSuccess`
    and `SetupMinDelayMs`;
  - every event ID;
  - upgrades and uninstalling.
- The [hkdfguard-native-windows README](https://github.com/runsecure/hkdfguard-native-windows)
  documents the C API and the design.
- [SecurityAssumptions.md](https://github.com/runsecure/hkdfguard-native-windows/blob/main/SecurityAssumptions.md)
  covers what the design relies on, and known TPM vendor behavior.
