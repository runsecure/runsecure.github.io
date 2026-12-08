---
title: Cryptography
sidebar_label: Overview
sidebar_position: 0
description: How HkdfGuard wraps data encryption keys under a hardware-held key with post-quantum symmetric cryptography, and how the language libraries encrypt data with them.
---

# Cryptography

HkdfGuard has two layers, and each does one cryptographic job:

1. **The native key wrapper**, one per operating system, protects a 32-byte **data encryption
   key (DEK)** under a **key encryption key (KEK)** that the TPM, Secure Enclave or HSM holds.
   It turns a DEK into a wrapped payload, the contents of a key file, and back.
2. **The language libraries** (.NET, Java, Go, Node.js, Python) use the unwrapped DEK to encrypt
   your data with AES-256-GCM.

This section describes both, precisely enough to review. The platform pages give each native
wrapper's exact construction and byte layout:

- [Windows: TPM and the Windows key storage providers](windows.md)
- [macOS: the Secure Enclave](macos.md)
- [Linux: TPM 2.0, PKCS#11, external secrets](linux.md)

## Post-quantum by default

Every native wrapper protects new payloads against a future quantum computer by default:

| Platform | Default construction | Classical option |
|---|---|---|
| Linux | [The symmetric suite](#the-symmetric-suite-linux-and-windows): HMAC-SHA-256 in an SP 800-108 KDF, then AES-256-GCM | None. Linux has only the symmetric suite. |
| Windows | The same symmetric suite, as **payload version 2** | Payload version 1, ECDH P-256, only when an administrator sets `ClassicalMode` to `1` |
| macOS | ML-KEM-1024 paired with P-256 in the Secure Enclave, then HKDF-SHA512 and AES-256-GCM. Needs macOS 26 or later. | P-256 ECDH, only when the policy sets `KekSuite` to `P-256` (for example, on Macs before macOS 26) |

**Why the change.** The symmetric parts of a wrap were never at risk. AES-256 keeps about 128
bits of strength against Grover's algorithm, and SHA-2 and HMAC are unaffected. The earlier
ECDH step was at risk. Shor's algorithm recovers a P-256 private key from its public key, and
with it every wrapping key the KEK ever produced. The public key was not hard to get: it sat in
the host's key store or key files. A copy of those files and the stored payloads was enough to
**harvest now and decrypt later**.

Linux and Windows hold symmetric keys in their TPMs and HSMs, so they use a construction with
**no public-key step at all**. The Secure Enclave holds only asymmetric keys, so macOS uses
ML-KEM instead.

## The symmetric suite (Linux and Windows)

The KEK is a 256-bit **HMAC-SHA-256 key** that the provider generates and never exports. Each
payload's wrapping key is one block of a **NIST SP 800-108 counter-mode KDF** with that HMAC as
its PRF, computed by the provider:

```text
K_wrap      = HMAC-SHA-256(KEK, [1]_32 || "hkdfguard-wrap-v1" || 0x00 || Context || [256]_32)
Context     = u16le(len(service)) || service || header
fingerprint = HMAC-SHA-256(KEK, [1]_32 || "hkdfguard-kek-fingerprint-v1" || 0x00 || [256]_32)
```

- `[1]_32` and `[256]_32` are the SP 800-108 counter and output length (256 bits), as 32-bit
  big-endian integers. One HMAC block is the whole output, so the counter is always 1.
- `header` is the payload's header bytes. They include a fresh **random 32-byte salt**, so every
  payload has its own wrapping key.
- `K_wrap` is the AES-256-GCM key directly. There is no HKDF step.

To wrap a DEK:

1. **Draw a random 32-byte salt and a 12-byte nonce.**
2. **Build the header**, which holds the version, the provider, the key identifier and the salt
   (and, on Linux, the nonce and the ciphertext's length).
3. **Ask the provider for two HMAC blocks** in one call: the fingerprint and `K_wrap`. On a TPM or
   HSM, the KEK never leaves the device. Only the outputs come back.
4. **Seal the DEK with AES-256-GCM** under `K_wrap`, with `header || fingerprint` as additional
   authenticated data (AAD) and a 16-byte tag.

Unwrapping reads the header from the payload, so the provider recomputes the same fingerprint
and the same `K_wrap`.

The labels, framing and byte order are identical on Linux and Windows, and the same known-answer
vectors pin both implementations. The `-v1` in the labels names the construction, not a
payload version.

### Only this host can create a payload

Computing `K_wrap` needs the KEK, and the KEK never leaves the TPM, HSM or secret file. There is
no public value anyone could use instead. That is the property that rules out ECIES, HPKE base
mode, and ML-KEM used as a plain KEM. With those, anyone holding the public key can encrypt to
it, and so could write a key file that unwraps to a DEK of their choice. With the symmetric
suite, **only code allowed to use the KEK can create a payload**, not just open one.

### A captured wrapping key opens one payload

The salt is in `Context`, so each payload's `K_wrap` is unique to it. If one is ever captured
(from memory, swap, or a discrete TPM's bus), it opens that one payload. HMAC outputs reveal
nothing about the KEK, so it doesn't help with the service's other payloads, and it can't be
used to forge new ones.

### Approved functions only

Every function is NIST-approved: HMAC-SHA-256 (FIPS 198-1), the SP 800-108 KDF, and
AES-256-GCM (SP 800-38D). Nothing depends on a discrete-logarithm or factoring problem. A
quantum computer gains only Grover's square-root speed-up against the 256-bit KEK and the
256-bit AES key, which leaves about 128 bits of security. The construction uses only approved
functions, but a FIPS 140 claim also needs a validated cryptographic module and a validated TPM
or HSM. Firmware TPMs such as Intel PTT and AMD fTPM are not validated.

### The KEK fingerprint

The **fingerprint** is a fixed HMAC output of the KEK: the same for every payload a KEK wraps,
and public. It identifies *which* key a service uses without revealing anything about it.
`hkdfguard provision` prints it, `hkdfguard retire` requires it, a Linux policy can pin it, and
every payload carries it.

Unwrap compares the payload's fingerprint with the service's current KEK *before* decrypting.
That makes "wrong key" (status -16) a distinct error from "tampered" (status -11). The
fingerprint is a check, never a lookup: the KEK is always chosen by the service name and the
payload's routing fields, then compared.

## What is authenticated

Every byte of a payload except the ciphertext and tag is authenticated twice:

- **in the key**: the header is part of `Context`, together with the length-framed service name;
- **by the tag**: the header and the fingerprint are AES-GCM's additional authenticated data.

So no header byte can be changed (a version, a provider tag, a key identifier) without the
unwrap failing, even when the changed value would itself parse.

The **service name** is never stored in the payload. It is bound into the key, so a payload
opened under the wrong service derives the wrong key, and its tag fails.

## What it does not protect against

- **Replay of an older key file.** A genuine payload stays genuine for as long as its KEK exists.
  Nothing in it records when it was made or whether it is the latest. Someone who can replace a
  key file can put back an older genuine one for the same service, and it unwraps normally.
  That is deliberate, so a rolled-back release can recover its own DEK. Each platform's file
  checks, and the separation of duties, decide who can replace a key file.
- **Moving a payload between machines.** A KEK never leaves its machine, so a payload opens only
  on the machine that wrapped it. Payload layouts differ between platforms for the same reason:
  nothing ever needs to read another platform's payload.
- **Code running as an account allowed to use the KEK.** It can unwrap, and it can wrap.

### What is still classical

- **Windows hosts with `ClassicalMode` set to `1`** use payload version 1, ECDH P-256. Those
  payloads are not quantum-safe.
- **A discrete TPM on Linux, at provisioning only.** The TPM key's authValue crosses the bus once,
  in a session salted by P-256 ECDH. Someone who records that moment, and later breaks P-256,
  could recover the authValue. Every later wrap and unwrap is protected by the authValue
  itself, which is symmetric. Firmware and virtual TPMs have no bus. See
  [Linux: bus protection](linux.md#bus-protection).
- **A discrete TPM on Windows** is an open question: whether the Platform Crypto Provider
  encrypts the HMAC response between the TPM and the host isn't documented. Firmware and virtual
  TPMs have no bus. See [Windows: what to know](windows.md#what-to-know).

## Payloads per platform

The byte layouts differ:

| | Windows | macOS | Linux |
|---|---|---|---|
| Size | 132 bytes | 125 bytes | 132 to 276 bytes |
| Default construction | Version 2: SP 800-108 HMAC-SHA-256, AES-256-GCM | Suite `0x02`: ML-KEM-1024 with P-256, HKDF-SHA512, AES-256-GCM | Version 1: SP 800-108 HMAC-SHA-256, AES-256-GCM |
| Where the KEK is used | TPM (Platform Crypto Provider), or the Software Key Storage Provider | Secure Enclave | TPM (`TPM2_HMAC`), HSM (`CKM_SHA256_HMAC`), or process memory for an external or ephemeral key |
| Version or suite field | Version byte: `2` (default) or `1` (classical) | Suite byte: `0x02` (default) or `0x01` | Version byte `1` |
| Records which provider wrapped it | Yes (1 = TPM, 2 = software) | No (one provider) | Yes (1 = TPM2, 2 = PKCS#11, 3 = external secret, 5 = ephemeral) |
| Nonce in the header | No (authenticated by GCM) | Yes | Yes |

Linux's version byte `1` and Windows's version byte `2` carry the same construction. Each
platform numbers its own payload versions.

## The data layer: AES-256-GCM in the language libraries

Once a DEK is unwrapped, the language libraries use it to encrypt your data. This layer is
symmetric throughout, and needs no change for quantum safety. Every library writes and reads
exactly the same bytes, so a value encrypted in one language decrypts in any other.

**The stored value** is text:

```text
enc::v<version>::<base64 of nonce || ciphertext || tag>
```

- `version` is the key version the value was encrypted under: the number the key file was
  registered with, or an ephemeral key's version. Decryption uses the key registered at that
  version. Encryption always uses the highest version, so rotating keys needs no re-encryption.
- `nonce` is 12 random bytes, drawn fresh for every encryption.
- `tag` is the 16-byte AES-GCM tag.

**Every value is bound to its purpose** through AES-GCM's additional authenticated data, so a
value encrypted for one purpose never decrypts under another:

| Used through | AAD (UTF-8) |
|---|---|
| A data encryption key, called directly | The bytes you pass. Pass a purpose's UTF-8, or a configuration key's AAD, to stay interchangeable with the rows below. |
| A data protector named `name` | `name` |
| A configuration value at `key` | `HkdfGuard.EncryptedConfiguration:` followed by `key` with ASCII letters upper-cased |
| A protected cache entry named `name` | `HkdfGuard.Cache:` followed by `name` with ASCII letters upper-cased |

Only ASCII letters are folded, so keys differing only in ASCII case share a value, as they do in
.NET configuration. Keys differing in non-ASCII case (`café` and `CAFÉ`) never do: reading under
the other spelling fails authentication, rather than revealing the value. A configuration value
copied to a different key, such as an admin connection string moved into a less privileged
setting, fails authentication too.

**Limits.** Because each nonce is random, a single key may encrypt at most 2³¹ values. That keeps
the chance of a repeated nonce negligible. The libraries log a warning at 2²⁸ encryptions, and
refuse to encrypt past the limit. Rotate before reaching it; ephemeral keys rotate on a schedule
by default.

**Keys in memory.** An unwrapped DEK is held in memory that is zeroed when its key ring closes.
Every key-refresh interval (1 to 300 seconds), the library unwraps the DEK again through the
native wrapper. If the KEK stops answering, the key **fails closed** after three failed refreshes
by default: encryption and decryption stop until access returns. A fail-open policy, which keeps
the last good key, is available but must be chosen explicitly.

**The pipeline protector** is the one exception to "DEKs come from the native wrapper". It
generates a random 32-byte key in memory, so a deployment pipeline can encrypt configuration
before the key is wrapped. It binds each value to its configuration key, as above. At the end of
the pipeline, its key is handed to `hkdfguard wrap` on standard input, and from then on it is an
ordinary wrapped DEK.

## Algorithms at a glance

For the symmetric suite, the default on Linux and Windows:

| Purpose | Algorithm |
|---|---|
| KEK | 256-bit HMAC-SHA-256 key, generated in and never leaving the TPM or HSM (or, for the Linux external-secret and ephemeral providers, 32 random bytes in a file or locked memory) |
| Wrapping-key derivation | NIST SP 800-108 counter-mode KDF, PRF HMAC-SHA-256 keyed by the KEK, label `hkdfguard-wrap-v1`, one 256-bit block |
| DEK wrapping | AES-256-GCM, 96-bit random nonce, 128-bit tag, AAD `header \|\| fingerprint` |
| KEK fingerprint | The same KDF, label `hkdfguard-kek-fingerprint-v1`, empty context |
| Data encryption | AES-256-GCM, 96-bit random nonce, 128-bit tag, purpose-bound AAD |
| DEK | 32 bytes from the operating system's CSPRNG |

The classical constructions, Windows payload version 1 and the macOS P-256 suite, are described
on their platform pages.
