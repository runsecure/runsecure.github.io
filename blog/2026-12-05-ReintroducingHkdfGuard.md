---
slug: reintroducing-hkdfguard-post-quantum
title: Re-introducing HkdfGuard with Post Quantum Algorithms
authors: [runsecure]
tags: [hkdfguard]
---

## The secret that protects your secrets, now quantum-safe

Every application that encrypts its configuration hits the same wall: the decryption key has to live somewhere. Usually it ends up in an environment variable, a file next to the app, or a vault token that is itself a secret. Encrypted config with a plaintext key beside it only moves the problem.

HkdfGuard is our answer. It is a set of open-source libraries that keep your application's data encryption keys wrapped under a key the operating system's security hardware holds: a TPM on Linux and Windows, the Secure Enclave on macOS. The key that protects your keys never enters your process.

When we [introduced HkdfGuard](/blog/introducing-hkdfguard) in October, that key was a P-256 elliptic-curve key. Since then we have replaced it, on every platform, with constructions that a future quantum computer can't break. **New key files are post-quantum by default** on Linux, Windows and macOS. This post walks through HkdfGuard again with that change in place: what it is, how it works now, and what changed.

<!-- truncate -->

## Why we changed the key

The data side of HkdfGuard was never at risk. AES-256 keeps about 128 bits of strength against a quantum computer, and SHA-2 and HMAC are unaffected. The risk was the one public-key step: each wrap did an ECDH with the service's P-256 KEK.

Shor's algorithm recovers a P-256 private key from its public key, and with that private key, every wrapping key the KEK ever produced. The public key wasn't hard to find: it sat in the host's key store or KEK files, and in every backup of them. A copy of those files and the stored key files would have been enough to **harvest now and decrypt later**. Key files protect long-lived secrets, so that was the attack worth closing first.

## What's in the box

HkdfGuard has two layers. A small native library on each OS talks to the security hardware. Language libraries on top give developers a familiar API for encrypting configuration, caches and in-process values.

| Layer | Library | Built on |
| --- | --- | --- |
| Native | [hkdfguard-native-linux](https://github.com/runsecure/hkdfguard-native-linux) | Rust; TPM 2.0, PKCS#11 HSMs, or a root-owned mounted secret |
| Native | [hkdfguard-native-windows](https://github.com/runsecure/hkdfguard-native-windows) | TPM via the Microsoft Platform Crypto Provider |
| Native | [hkdfguard-native-mac](https://github.com/runsecure/hkdfguard-native-mac) | Apple Secure Enclave |
| Language | [hkdfguard-dotnet](https://github.com/runsecure/hkdfguard-dotnet) | The reference design; DI and `IConfiguration` integration |
| Language | [hkdfguard-java](https://github.com/runsecure/hkdfguard-java) | Java 21+, with a Spring Boot starter |
| Language | [hkdfguard-go](https://github.com/runsecure/hkdfguard-go) | Go |
| Language | [hkdfguard-node](https://github.com/runsecure/hkdfguard-node) | TypeScript |
| Language | [hkdfguard-python](https://github.com/runsecure/hkdfguard-python) | Python 3.12+ |

Every native library exposes the same plain C API. Every language port uses the same `enc::v<version>::<base64>` value format, so a value encrypted by the .NET library decrypts in Java, Go, Node or Python, and a mixed fleet shares one deployment process. The post-quantum change is entirely inside the native libraries: **application code, the C API and the value format are unchanged.** All of it is licensed under MPL 2.0.

## How it works

HkdfGuard uses a classic two-key hierarchy. A **data encryption key (DEK)** is a random 256-bit AES key that encrypts your data. A **key encryption key (KEK)**, one per service, lives in the TPM, Secure Enclave or HSM. The KEK wraps the DEK, and only the wrapped DEK ever touches disk.

A deployment works in three steps:

1. **Provision.** A security admin creates a KEK for the service once per host, e.g. `hkdfguard provision -sn com.company.orders`. The service name is a public identifier, not a secret. The command prints the KEK's fingerprint; record it.
2. **Encrypt and wrap.** The pipeline generates a fresh DEK for this deployment and encrypts the app's secrets with it. On the target host, the DEK is wrapped under the KEK into a key file, and the plaintext DEK is discarded.
3. **Run.** At startup the app asks the native library to unwrap the key file. The hardware does the KEK operation, and the DEK is held in pinned memory and zeroed when no longer needed.

![Deployment flow: the pipeline encrypts config with a fresh DEK, the DEK is wrapped under the KEK on the host, and the application unwraps it at start. The KEK never leaves the security hardware; only the wrapped DEK touches disk.](/img/blog/hkdfguard-deployment-flow-pq.svg)

## What the KEK is now

The hardware decides the construction. TPMs and HSMs can hold symmetric keys, so Linux and Windows drop the public-key step altogether. The Secure Enclave holds only asymmetric keys, so macOS uses ML-KEM.

| Platform | Default | Classical option |
| --- | --- | --- |
| Linux | An HMAC-SHA-256 KEK, then AES-256-GCM | None: it is the only suite |
| Windows | The same symmetric suite, as payload version 2 | ECDH P-256 (payload version 1), only if an administrator sets `ClassicalMode` |
| macOS 26 and later | ML-KEM-1024 paired with P-256 in the Secure Enclave, then HKDF-SHA512 and AES-256-GCM | ECDH P-256, only if the policy sets `KekSuite` to `P-256` |

### Linux and Windows: no public key at all

The KEK is a 256-bit **HMAC-SHA-256 key**, generated in the TPM or HSM and never exported. Each payload's wrapping key is one block of a NIST SP 800-108 KDF, with the KEK's HMAC as the pseudo-random function:

```text
K_wrap = HMAC-SHA-256(KEK, [1]_32 || "hkdfguard-wrap-v1" || 0x00 || Context || [256]_32)
Context = u16le(len(service)) || service || payload header
```

The payload header holds a fresh random salt and nonce, so every payload gets its own key. The DEK is then sealed with AES-256-GCM. Every function in the construction is NIST-approved, and nothing depends on a discrete-logarithm or factoring problem: a quantum computer gets only Grover's square-root speed-up, which leaves about 128 bits of security.

The KEK's **fingerprint** is now an HMAC output too, with its own label. It identifies the key without revealing anything about it.

### macOS: an ML-KEM-1024 hybrid

A macOS KEK is now two Secure Enclave keys: an **ML-KEM-1024** key and a P-256 key. When the KEK is created, a secret `K` is encapsulated to the ML-KEM key once, and only the ciphertext is kept. From then on, getting `K` back means decapsulating in the enclave. Each payload's key chains two secrets through HKDF-SHA512: `K`, and a per-payload ECDH secret `Z` from the P-256 key. The wrapping key stays secret as long as either one does.

So a `K` captured from memory is useless without this Mac's enclave, and a quantum computer that breaks the P-256 half still learns nothing that gives `K`. Payloads stay at 125 bytes. ML-KEM-1024 in the Secure Enclave needs macOS 26 or later; on an older Mac, provisioning fails rather than quietly falling back to P-256.

### Why it's still called HkdfGuard

The original design ran every wrap through HKDF, and the name came from there. macOS still does. Linux and Windows now derive their wrapping keys with an HMAC-based SP 800-108 KDF instead: a close relative, built from the same HMAC. The name stays.

## For the security team

The design choices worth knowing, updated for the new constructions:

- **Key files are useless off the host.** A stolen key file, backup or container image can't be unwrapped anywhere except on the machine whose hardware holds the KEK.
- **Harvest-now, decrypt-later is closed.** On Linux and Windows there is no public key to harvest. On macOS, the ML-KEM public key and stored ciphertext don't give up `K`, to a classical or a quantum attacker.
- **Payloads can't be forged.** We deliberately avoided ECIES, HPKE base mode and plain ML-KEM encryption. With those, anyone who knows the KEK's public key could mint a key file that unwraps to a DEK they chose, then read everything the app encrypts afterward. In HkdfGuard, creating a valid payload needs the KEK itself, just like opening one. The [design note](https://github.com/runsecure/hkdfguard-native-linux/blob/main/docs/why-hmac-prf.md) and [ADR-0001](https://github.com/runsecure/hkdfguard-native-linux/blob/main/docs/adr/0001-post-quantum-wrapping-suite.md) walk through the attack and the trade-offs.
- **A leaked wrapping key opens one payload, not all.** Each payload's key is derived from its own salt. A key captured from a core dump opens that payload alone, says nothing about the KEK, and can't be used to forge new ones.
- **Everything is bound.** Service name, provider, KEK fingerprint and payload version are all bound into the derived key and checked by the AES-GCM tag. A payload can't be replayed under another service or relabelled to a weaker provider. In the language libraries, each configuration value is bound to its setting name, so an attacker who can edit a config file can't move an admin connection string into a less privileged setting.
- **No silent downgrade.** Windows refuses to unwrap a payload of the version it isn't configured for, before it opens any key. macOS can refuse P-256 entirely with `RequirePostQuantum`. A provider that is present but misconfigured is an error, never a fallback to something weaker.
- **Fails closed.** The libraries re-check KEK access on a timer. If the TPM grant or HSM access is revoked, a running process stops decrypting within a few refresh intervals rather than running on indefinitely.
- **TPM keys are guarded on Linux.** Each service's TPM key has its own random authorization value, readable only by the groups the policy names, and the TPM session is salted to a storage key you pin at first provisioning.
- **Separation of duties.** On Linux, only root provisions KEKs, only root or a member of `hkdfguard-deployers` writes key files the library trusts, and the application only unwraps. Key files anyone else could have replaced are refused.
- **Process hardening.** Opt-in calls disable core dumps and block same-user debugger attach. On Linux, an audit trail goes to syslog's authpriv facility.

What it does not do: it can't protect you from code that is already allowed to use the KEK. On a host, that boundary is who can reach the TPM or HSM, so keep that group small.

### What is still classical

We'd rather say this plainly:

- **Windows hosts with `ClassicalMode` set** use ECDH P-256 payloads, and macOS KEKs created with `KekSuite` `P-256` are P-256 too. Both are opt-ins, for machines that can't do better yet.
- **A discrete TPM on Linux, at provisioning only.** A new TPM key's authorization value crosses the bus once, in a session salted by P-256 ECDH. Someone who recorded that moment and later broke P-256 could recover it. Every later wrap and unwrap is protected by the authorization value itself, which is symmetric. Firmware and virtual TPMs have no bus.
- **A discrete TPM on Windows** is an open question: Microsoft doesn't document whether the Platform Crypto Provider encrypts the HMAC response between the TPM and the host.

The [cryptography guide](/docs/guides/cryptography) has the full construction, byte layouts and error codes for each platform.

## Upgrading from the October release

The new constructions apply to new KEKs. A KEK's type is fixed when it is created, so moving a service over is a rotation:

1. Install the new native library. On Linux, that is 0.9.1 or later.
2. Retire the service's KEK and provision a new one, or provision under a new service name and retire the old one last, so old key files keep working while new ones roll out.
3. Wrap the service's DEKs again under the new KEK.

On Linux, external secrets are now 32 random bytes from `openssl rand`, not a P-256 key; see [external secrets](/docs/guides/externalsecrets). On Windows, a host that had `ClassicalMode` set must keep it until its version 1 key files are wrapped again. On macOS, once no service has a P-256 KEK left, set `RequirePostQuantum` so none can come back.

Your application doesn't change. Your encrypted configuration doesn't either: only the key files are new.

## For developers

Application code never sees the KEK and rarely sees the DEK. You build a `KeyRing` from a service name and one or more key files, then ask it for protectors. In .NET:

```csharp
var ring = await new KeyRingBuilder()
    .WithServiceName("com.company.orders")
    .WithKeyRefreshInterval(60) // seconds between KEK access checks
    .WithKeyWrapper(new NativeHkdfKeyWrapperV1("com.company.orders"))
    .WithCryptoProviderFactory(new AesGcmCryptoProviderFactory(logger))
    .WithKeyFile(version: 1, pathToFile: "/var/lib/orders/dek.wrapped")
    .BuildAsync(cancellationToken);

IDataProtector protector = ring.CreateProtector("session-tokens");
string encrypted = protector.Encrypt("secret value".AsSpan()); // "enc::v1::..."
```

That is the same code as in October: the post-quantum KEK is entirely the native library's business. The protector name is bound into every ciphertext as associated data, so a value encrypted for one purpose won't decrypt under another. Beyond raw protectors, the libraries include:

- **Encrypted configuration.** Drop-in wrappers for `IConfiguration` in .NET and the Spring `Environment` in Java decrypt `enc::` values on read.
- **Protected caches.** In-memory caches that keep values encrypted at rest in RAM.
- **Runtime keys.** `WithEphemeralKey` generates a key at startup that never touches disk, for values that don't need to outlive the process.
- **Observability.** OpenTelemetry spans and metrics with the same names in every language.

The Java, Go, Node and Python APIs follow the same shape in their own idioms. The [getting-started guides](/docs/guides/gettingstarted) take one machine, and each language, from nothing to a hardware-protected key file.

## Encrypt before you persist

The deployment pipeline is where secrets are most exposed: they have to be written into configuration somewhere, and the key that protects them has to come from somewhere too. HkdfGuard's **pipeline data protector** closes that gap. Nothing secret reaches a disk or a volume unencrypted, and the key that encrypted it reaches one only after it has been wrapped.

1. **Generate the key in memory.** The pipeline data protector creates a random 32-byte DEK in the pipeline's own memory. It is never written to a file, a variable store or a log.
2. **Encrypt every secret before it is persisted.** Each secret is encrypted under that DEK and bound to the configuration key it will be stored under, such as `ConnectionStrings:Admin`. Only the `enc::v1::...` ciphertext is ever written into configuration, a volume or a repository. A value later moved to a different setting fails to decrypt.
3. **Wrap the DEK before it is persisted.** On the target host, the pipeline hands the same 32 bytes to `hkdfguard wrap` on standard input: never as an argument or an environment variable, where process listings and CI logs would record it. The tool wraps it under the host's KEK, and only the wrapped key file is written.
4. **Zero the DEK.** The protector zeroes the key, and its base64 form, as soon as the wrap completes. From then on, the only copy is the wrapped one.

In .NET:

```csharp
using var pipeline = new AesGcmPipelineDataProtector(new DefaultFormatProvider(), keyVersion: 1);

// 1-2. Encrypt each secret for the setting it will be stored under; persist only the ciphertext.
string adminConnection = pipeline.Encrypt("Server=db;Password=s3cret", "ConnectionStrings:Admin");

// 3. Hand the same key to the native tool on standard input, from a buffer that is zeroed afterwards.
var start = new ProcessStartInfo("hkdfguard") { RedirectStandardInput = true, UseShellExecute = false };
foreach (var arg in new[] { "wrap", "--service-name", "com.company.orders",
                            "--key-file-path", "/etc/orders/keys/orders.v1.key", "--dek-stdin" })
    start.ArgumentList.Add(arg);

using var tool = Process.Start(start)!;
var base64Key = pipeline.GetKeyAsBase64();
Span<byte> ascii = stackalloc byte[base64Key.Length];
try
{
    Encoding.ASCII.GetBytes(base64Key, ascii);
    tool.StandardInput.BaseStream.Write(ascii);
}
finally
{
    CryptographicOperations.ZeroMemory(ascii);
}
tool.StandardInput.Close();
tool.WaitForExit();
// 4. Disposing the pipeline protector zeroes the key.
```

At runtime the application registers that key file at version 1, and its encrypted configuration decrypts as usual. Every language port has the same pipeline protector.

One caveat: a key can only be wrapped on the machine that holds the KEK, so the plaintext DEK has to reach that machine. "Never persisted unwrapped" holds end to end when the pipeline step runs on the target host, or hands the key to it over a protected channel. If your pipeline encrypts on a build server, treat the hop to the host as carrying a secret.

## Cloud key management has landed

In October, cloud key wrappers were on the roadmap. They have since shipped: **AWS KMS, Azure Key Vault, Google Cloud KMS and HashiCorp Vault transit** key wrappers are available in every language library, for workloads with no host of their own, such as containers, serverless functions and autoscaled fleets. Each one slots in where the native key wrapper would, with no other change to application code. With a cloud key wrapper, the KEK's protection becomes the key service's: its access policies, audit logs and HSMs. See the [key wrapper guides](/docs/guides/keywrappers) to choose between them.

## Try it

The code is on GitHub under [runsecure](https://github.com/runsecure). For a first look, start with [hkdfguard-dotnet](https://github.com/runsecure/hkdfguard-dotnet) or the native library for your OS. The Linux library ships `.deb` and `.rpm` packages and a container overlay image.

If you protect credentials for a living, we'd especially like your eyes on the new constructions: the symmetric suite on Linux and Windows, and the ML-KEM hybrid on macOS. Issues, design questions and pull requests are all welcome.
