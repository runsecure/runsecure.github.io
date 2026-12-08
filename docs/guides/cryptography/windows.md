---
title: Windows key wrapper
sidebar_label: Windows
sidebar_position: 1
description: The exact cryptographic construction and payload format of HkdfGuard's Windows key wrapper, post-quantum payload version 2 and classical version 1, over the TPM or the Windows software key store.
---

# Windows key wrapper

`HkdfGuard.dll` wraps a 32-byte DEK under a KEK that a Windows key storage provider (KSP) holds.
Every payload is exactly **132 bytes**. The machine uses one of two payload versions:

| Version | Construction | KEK | When |
|---|---|---|---|
| **2, post-quantum** | [The symmetric suite](index.md#the-symmetric-suite-linux-and-windows): SP 800-108 with HMAC-SHA-256 keyed by the KEK, then AES-256-GCM | A symmetric HMAC-SHA-256 key. No public key. | **The default** |
| 1, classical | ECDH P-256 against a per-payload hashed point, then HKDF-SHA512, then AES-256-GCM | A P-256 key-agreement key | Only when an administrator sets `ClassicalMode` to `1` |

Version 2 is byte for byte the Linux library's construction, with the same labels and framing,
pinned by the same known-answer values.

## Choosing the version: `ClassicalMode`

The machine policy value `HKLM\Software\Policies\HkdfGuard\ClassicalMode` (`REG_DWORD`) selects
the one version a machine uses, for every KEK, wrap and unwrap:

| `ClassicalMode` | Wrap writes | Unwrap accepts | `provision` creates |
|---|---|---|---|
| absent or `0` | version 2 | version 2 only | the version 2 KEK |
| `1` | version 1 | version 1 only | the version 1 KEK |
| anything else, the wrong type, or an unreadable policy key | fails: invalid policy (-9), event 2004 | fails | fails |

There is no fallback and no migration:

- **Unwrap checks the version first.** It compares the payload's version byte with the policy
  *before* any key is opened. Any other version fails with `PAYLOAD_VERSION_REFUSED` (-13) and
  logs event 2003. The version byte is also bound into each version's key derivation, so
  rewriting it gains nothing.
- **Wrap never writes the other version.** A machine that can't do version 2 doesn't drop to
  version 1. It fails, as in [Machines that can't do version 2](#machines-that-cant-do-version-2).
- **Changing `ClassicalMode` on a machine with existing key files makes them unreadable** until
  it is changed back. The change touches no key. A version 1 KEK and a version 2 KEK for the same
  service can exist side by side, under different names.

To move a service to the other version, set the value, run `provision` (which creates that
version's KEK, with a new fingerprint) and wrap its DEKs again.

:::warning Upgrading a machine provisioned under version 1
Key files wrapped by a release before version 2 existed are version 1. After upgrading, the
default is version 2, and unwrap refuses them (-13). Before upgrading such a machine, either set
`ClassicalMode` to `1`, or plan to provision version 2 KEKs and wrap every DEK again.
:::

```powershell
reg add HKLM\Software\Policies\HkdfGuard /v ClassicalMode /t REG_DWORD /d 1 /f   # classical (version 1) only
```

## The KEK

Both versions' KEKs share everything but the key type:

| Property | Value |
|---|---|
| Held by | The **Microsoft Platform Crypto Provider** (the TPM or vTPM), or the **Microsoft Software Key Storage Provider** |
| Export | Never. Every KEK is created non-exportable, and every open checks it still is. |
| Scope | Machine-wide (`NCRYPT_MACHINE_KEY_FLAG`), not tied to the account that created it |
| Created by | `hkdfguard_create_kek` only, from an elevated process. Wrapping and unwrapping never create one. |
| Access | The key's own access list: SYSTEM, Administrators and `HkdfGuardAdmins` full control, plus use for the groups machine policy names when it is created. The provider checks the caller against it on every use. |
| Opened with | `NCRYPT_SILENT_FLAG`, so a key that would need a UI prompt fails instead |

The key type and name depend on the version and the provider:

| Version | Provider | Key name | Key | How the KEK is used |
|---|---|---|---|---|
| 2 | Platform Crypto Provider | `hkdfguardwin_<service>_v1_hmac` | `HMAC-SHA256`, with the PCP's signature key usage | `NCryptSignHash` over the SP 800-108 block returns its HMAC-SHA-256, computed in the TPM |
| 2 | Software KSP | `hkdfguardwin_<service>_v1_kdf` | `SP800_108_CTR_HMAC`, 256 bits | `NCryptKeyDerivation` with the label and context builds the same block and returns the same HMAC, inside the KSP |
| 1 | either | `hkdfguardwin_<service>_v1` | P-256 (ECDH) | `NCryptSecretAgreement` with a hashed point |

The `_v1` in every name is the KeyId, always `1`, not the payload version. The suffix after it
names the key type, so the two versions' keys never collide.

Every open of a version 2 KEK checks the algorithm name; on the TPM, the signature usage and that
the key is hardware-backed; that it isn't exportable; and its access list. A key of another type
under a version 2 name is `KEK_INVALID` (-19) and is never used. Every PRF call passes a 32-byte
output buffer and requires exactly 32 bytes back.

### Checking the provider's HMAC

- **Software KSP.** Once per process, before first use, a throwaway exportable
  `SP800_108_CTR_HMAC` key is made the same way. Its derivation must equal BCrypt's own
  HMAC-SHA-256 over a fingerprint block and a wrap block, or the KSP isn't used.
- **TPM.** The Platform Crypto Provider won't import a known HMAC key, so its output can't be
  checked against a known answer. The fingerprint pins it instead. It is itself an HMAC output, so
  a TPM whose output changed would no longer match any payload's fingerprint, and unwrap fails
  with `KEK_FINGERPRINT_MISMATCH` (-16) before any decryption.

### Where the KEK goes: `KeyStoragePolicy`

The `KeyStoragePolicy` machine policy chooses the provider, with the same rules for both
versions:

- `PreferTpm`, the default, uses the TPM when one is usable and the software provider otherwise
  (event 1001).
- `RequireTpm` uses the TPM or fails. It also refuses, on unwrap, a payload that routes to a
  software key.
- `SoftwareOnly` always uses the software provider.

Under `PreferTpm`, a TPM that errors, or an existing TPM key that fails verification or that
the caller may not open, fails the call instead of quietly falling back: a software KEK beside it
would split the service. Every payload records which provider protected it.

Every create, open and use verifies the key's properties and access list. A newly created key
that fails any check is deleted by the same call. An existing key is never deleted or replaced by
the library; only the `hkdfguard retire` command deletes one, after the operator confirms its
fingerprint.

### Machines that can't do version 2

For version 2, the TPM is unusable when the Platform Crypto Provider can't be opened, reports
no TPM, or can't create the HMAC-SHA-256 key. (Anything that attempt created is deleted first.)
Then:

- under `PreferTpm`, the KEK goes in the software key store, with event 1001;
- under `RequireTpm`, or for a TPM payload or KEK, the call fails with `PROVIDER_UNAVAILABLE`
  (-3) and logs **event 2008**, naming the reason and the fixes: repair the TPM, change
  `KeyStoragePolicy`, or set `ClassicalMode` to `1`.

Event 2008 is logged on every failing call, not once per process, so it can't be missed.
Version 2 never falls back to version 1, whatever the policy.

## Wrapping, version 2

1. **Draw** a 32-byte salt and a 12-byte nonce from `BCryptGenRandom`.
2. **Build the header:** bytes 0 to 39 of the payload (Version `2`, ProviderType, Reserved,
   KeyId, Salt).
3. **Compute two SP 800-108 blocks with the KEK**, on its own provider:
   - the fingerprint: label `hkdfguard-kek-fingerprint-v1`, empty context;
   - the wrapping key: label `hkdfguard-wrap-v1`, context
     `u16le(len(service)) || service || header`.

   On the TPM, each is one `NCryptSignHash` over the block. In the software KSP, each is one
   `NCryptKeyDerivation`. The longest block is 196 bytes, for a 128-byte service name.
4. **Seal** the DEK with AES-256-GCM (`BCryptEncrypt`) under the wrapping key, with
   `header || fingerprint` as AAD.

## Wrapping, version 1 (classical)

1. **Draw** a 32-byte salt and a 12-byte nonce from `BCryptGenRandom`.
2. **Hash the salt to a P-256 point** H, with RFC 9380 hash-to-curve, suite
   `P256_XMD:SHA-256_SSWU_RO_`, under the DST
   `HkdfGuard-payload-ECDH-point-V01-CS01-with-P256_XMD:SHA-256_SSWU_RO_`.
3. **Agree on a shared secret** with `NCryptSecretAgreement(KEK, H)` on the KEK's own provider.
   For a TPM key, this runs inside the TPM. The secret is taken out raw (`BCRYPT_KDF_RAW_SECRET`),
   and reversed from CNG's little-endian order to big-endian.
4. **Derive the wrapping key** with HKDF-SHA512:
   - salt: the payload's salt;
   - IKM: Z, big-endian;
   - info: `"hkdfguard-wrap-v1:" || u16le(len(service)) || service || header || fingerprint`;
   - output: 32 bytes.

   The fingerprint is the SHA-256 of the KEK's public key, as the raw 64-byte `X || Y`.
5. **Seal** the DEK with AES-256-GCM, with `header || fingerprint` as AAD.

Nobody knows the discrete logarithm of a point that came out of a hash, so this too needs the
KEK's private key to create a payload. But the KEK's public key is not secret, and a quantum
computer could recover the private key from it. That is why version 2 is the default.

In both versions, the wrapping key, any shared secret and every intermediate buffer are wiped
before the call returns.

## Payload layout

All integers are little-endian. The layout is the same for both versions and both providers.

| Offset | Size | Field | Notes |
|---:|---:|---|---|
| 0 | 1 | Version | `2` (post-quantum) or `1` (classical) |
| 1 | 1 | ProviderType | `1` = Platform Crypto Provider (TPM), `2` = Software Key Storage Provider |
| 2 | 2 | Reserved | Must be `0` |
| 4 | 4 | KeyId | Always `1`. A new KEK means a new service name, not a new KeyId. |
| 8 | 32 | Salt | Random per payload. Version 2: in the wrapping key's KDF context. Version 1: hashed to the ECDH point, and HKDF's salt. |
| 40 | 12 | Nonce | AES-GCM IV |
| 52 | 32 | Ciphertext | The AES-256-GCM encrypted DEK |
| 84 | 16 | Tag | AES-GCM tag |
| 100 | 32 | KekFingerprint | Version 2: the KEK's fingerprint HMAC output. Version 1: `SHA-256(X \|\| Y)` of the KEK's public key, **without** a `0x04` prefix. |

The **header** is bytes 0 to 39. It goes into the wrapping key (version 2: the KDF context;
version 1: HKDF's info), and `header || KekFingerprint` is the AES-GCM AAD. Everything a parser
reads or routes on is authenticated: a payload whose version, provider type or KeyId was
rewritten fails, even when the rewritten value would parse. The nonce isn't in the header,
because AES-GCM generates it after the header is fixed. GCM authenticates it inherently: a
different nonce changes both the keystream and the tag.

## Unwrapping

Each step runs only if the one before it passed:

1. **Parse the payload.** It must be exactly 132 bytes, with Reserved `0`, a known ProviderType
   and KeyId `1`. Otherwise it is rejected as malformed (-10). A version other than `1` or `2` is
   -12.
2. **Check the version against `ClassicalMode`.** A payload of the version this machine doesn't
   use is -13, with no key opened.
3. **Open the KEK** of that version, chosen by the service name, the ProviderType and the KeyId.
   Under `RequireTpm`, a software ProviderType is refused here.
4. **Compare the fingerprint** of the opened KEK with the payload's KekFingerprint. A mismatch is
   -16, with no wrapping key derived.
5. **Derive the wrapping key** as for wrapping.
6. **Open with AES-256-GCM.** A tag that doesn't verify is -11: the payload was altered, or
   opened under the wrong service.

`BCryptDecrypt` can write unauthenticated plaintext into the output buffer before it reports a
tag mismatch. So on **any** failure, unwrap zeroes the caller's whole output buffer.

## What to know

- **The TPM's HMAC key is documented only in part.** The signature key usage it needs, and that
  signing with it means HMAC, are observed behavior of the Platform Crypto Provider. A Windows
  update could change either. A changed output is caught by the fingerprint check, and a refused
  one fails closed.
- **The TPM's HMAC can't be checked against a known answer**, only shown to be a keyed function
  of its input that stays the same.
- **Discrete TPMs.** It isn't documented whether the Platform Crypto Provider encrypts the HMAC
  response between the TPM and the host. On a discrete TPM, someone recording the bus might
  capture wrapping keys. Each one opens only its own payload. Firmware and virtual TPMs have no
  bus. The test suite has passed on an Intel PTT firmware TPM, an STMicroelectronics discrete TPM,
  an AMD firmware TPM, and Hyper-V virtual TPMs.
- **Two key types per provider** exist while version 1 is supported. `status` lists both, and
  `retire` handles both: it acts on this machine's version, and `--version 1` or `--version 2`
  selects the other.
- **A cleared TPM loses every TPM KEK**, of either version, and the key files wrapped under them.

## Key files

`hkdfguard_open_file` reads a key file and returns the payload **still wrapped**. It never opens
a KEK. Before reading, it refuses a path that could have been planted or swapped:

- symbolic links, junctions and other reparse points, at the path or above it;
- 8.3 short names;
- UNC, mapped, SUBST and device paths;
- a file or folder that an untrusted account can write, delete, rename or re-permission;
- a folder below the drive root that lets an untrusted account create entries in it.

Who counts as trusted follows the [security model](../separationofduties.md#windows). The file
must be exactly 132 bytes. A file that holds what looks like an *unwrapped* DEK (32 raw bytes, or
64 hex digits, or base64 of 32 bytes) is refused as -37 and logged as event 2006, without its
contents being returned or logged.

## Process hardening

`hkdfguard_harden_process` is an opt-in, same-user barrier around the process that holds an
unwrapped DEK. It:

- leaves the heap out of Windows Error Reporting crash reports;
- replaces the process's and its current threads' access lists, so only SYSTEM can read or write
  the process's memory, inject threads or duplicate its handles.

The strict form (`HKDFGUARD_HARDEN_REQUIRE_PROTECTED_SIGNATURE`) also replaces the token's default
access list and the token's own, so threads started later are closed too. The `hkdfguard` tool
uses the strict form, and holds the DEK it reads in one `VirtualLock`ed buffer that is wiped before
it is freed.

## Audit

Every wrap and unwrap writes an event to the Windows Application log. Each records the payload
version, the KEK fingerprint and a SHA-256 of the payload. The fingerprint and the hash are
public and reveal nothing about the DEK, but they tie each unwrap to the wrap that produced it,
which makes a replayed older payload visible. No key material is ever logged.

The events that concern the payload version:

| ID | Level | Meaning |
|---|---|---|
| 2003 | Warning | Unwrap rejected a tampered, corrupted or misdirected payload, **or one of the version this machine doesn't use** |
| 2004 | Error | A machine policy value, `ClassicalMode` included, is invalid, so calls fail |
| 2008 | Error | Payload version 2 is unavailable on this machine. Names the reason and the fixes. |

## Source

The construction is in
[hkdfguard-native-windows](https://github.com/runsecure/hkdfguard-native-windows):

| File | What it holds |
|---|---|
| `src/sp800_108.cpp` | Version 2: the SP 800-108 blocks |
| `src/kek_v2.cpp` | Version 2: KEK creation, verification, and the provider HMAC calls |
| `src/hash_to_curve.cpp` | Version 1: the salt-to-point hash |
| `src/ecdh_hkdf.cpp` | Version 1: ECDH, HKDF and the fingerprint |
| `src/kek_store.cpp` | Version 1: KEK creation and verification |
| `src/aes_gcm.cpp` | AES-256-GCM, both versions |
| `src/wire_format.h` | The payload layout |
| `src/policy.cpp` | `ClassicalMode`, `KeyStoragePolicy` and the other machine policy values |
| `tests/test_v2_kek.cpp` | Version 2's known-answer values, shared with Linux |

[docs/adr/0001-post-quantum-payload-version-2.md](https://github.com/runsecure/hkdfguard-native-windows/blob/main/docs/adr/0001-post-quantum-payload-version-2.md)
records the decision, the options rejected (a hybrid, ML-KEM-1024, a DPAPI-protected secret) and
the evidence from each provider. `SecurityAssumptions.md` lists what the design relies on, and
known TPM vendor behavior.
