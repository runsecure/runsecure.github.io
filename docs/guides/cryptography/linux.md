---
title: Linux key wrapper
sidebar_label: Linux
sidebar_position: 3
description: The exact post-quantum cryptographic construction and payload format of HkdfGuard's Linux key wrapper, and how each provider (TPM 2.0, PKCS#11, external secret, ephemeral) holds its symmetric KEK.
---

# Linux key wrapper

`libhkdfguard.so.1` wraps a 32-byte DEK under a symmetric **HMAC-SHA-256 KEK** held by one of four
**providers**. It uses [the symmetric suite](index.md#the-symmetric-suite-linux-and-windows), with
RustCrypto for HMAC-SHA-256 and AES-256-GCM:

```text
HMAC-SHA-256 (SP 800-108 block, keyed by the KEK)  ->  AES-256-GCM
```

There is no public-key step anywhere, so the construction is **post-quantum by default, and
the only one**. Linux has no classical suite, no suite setting in the policy, and no version
dispatch. Payloads are **132 to 276 bytes**, depending on the provider's key identifier.

:::note Coming from 0.9.0
The symmetric suite arrived in `0.9.1` and replaced the pre-release ECDH construction outright.
TPM key files and external secrets from `0.9.0` are refused: provision TPM keys again, generate
new 32-byte external secrets, and wrap every DEK again.
:::

## The KEK, provider by provider

Every provider holds a 256-bit HMAC-SHA-256 key and computes HMAC-SHA-256 over an input it is
given. Where that key lives, and where the HMAC is computed, is what differs:

| Provider | Payload tag | KEK | Where the HMAC is computed |
|---|---:|---|---|
| TPM 2.0 | `1` | A keyed-hash object the TPM generated, saved as an encrypted key file | Inside the TPM, one-shot `TPM2_HMAC` |
| PKCS#11 | `2` | A 256-bit generic secret key generated on the HSM or token, and kept there | On the token, `C_Sign` with `CKM_SHA256_HMAC` |
| External secret | `3` | Exactly 32 random bytes in a root-owned file the platform mounts | In process memory |
| Ephemeral | `5` | 32 random bytes in locked process memory, lost when the process exits | In process memory |

Every provider implements the same contract: it is handed the two SP 800-108 blocks and returns
their HMACs. Only this library's `crypto.rs` builds the blocks and runs AES-GCM, so providers
never see a DEK or a wrapping key's use.

Wrapping uses the first provider that holds a key for the service, in policy order. Unwrapping
always uses the provider the payload names: the provider tag is in the payload, and
authenticated. A provider that is present but failing ends the call, rather than falling through
to a weaker one.

Unwrap also refuses a payload that names a provider **later** in the policy order than one that
holds a key for the service now. The tag is authenticated only under the key of the provider it
names, so someone holding a weaker provider's key could otherwise make a payload naming that
provider. Payloads from before a service moved to a stronger provider are re-wrapped with
`selection.allow_unwrap_from_lower_provider = true`, set only for as long as that takes.

### TPM 2.0

Each service's KEK is an ordinary TPM key: a **keyedHash object with the HMAC-SHA-256 scheme**,
which `TPM2_Create` generates under the Owner hierarchy's storage root key (SRK), the TCG's
standard ECC P-256 storage key. Its attributes:

- `fixedTPM` and `fixedParent`: it can never move to another TPM or parent;
- `sensitiveDataOrigin`: the TPM generated the key itself;
- `userWithAuth`, and `noDA`, so dictionary-attack lockout never blocks it;
- `sign`, and not `decrypt` or `restricted`.

The result is saved as a **key file**, `/var/lib/hkdfguard/tpm/<service>.tpmkey`, in the TPM 2.0
key file format (`-----BEGIN TSS2 PRIVATE KEY-----`) that the OpenSSL tpm2 provider also uses. Its
private half is encrypted and integrity-protected under the SRK, so the file is useless on any
other TPM.

Every key also has a random 32-byte **authValue**, kept beside it in `<service>.tpmauth`. The
authValue is what authorizes each use of the key, and it keys the session that protects each
`TPM2_HMAC` on the bus (below).

Every wrap and unwrap re-creates the SRK from its template, loads the key file under it with
`TPM2_Load`, runs one one-shot `TPM2_HMAC` per input, and flushes everything. Nothing stays on
the TPM, and no persistent handle is used. The provider never uses the multi-command
`TPM2_HMAC_Start` sequence: on an Intel PTT firmware TPM, that sequence put the TPM into failure
mode until a reboot. Every input fits in one command, under the 1024 bytes a TPM accepts per
call.

The library refuses a key file whose key lacks `fixedTPM`, `fixedParent` or
`sensitiveDataOrigin`, or differs in any other attribute from the keys it creates. A TPM refuses
to import an object with `fixedTPM` set, so such a key was generated inside this TPM and never
duplicated out: **no key file can hold an HMAC key anyone knows.** A key file holding an ECC key,
from the pre-release ECDH format, or an HMAC key with an empty password, is refused with a
message to delete it and provision again.

**The TPM proves itself first.** When the provider connects, its self-test checks that the SRK
re-derives identically, and runs a known-answer `TPM2_HMAC` over the longest input, compared with
software HMAC-SHA-256. A TPM whose HMAC disagrees is refused before it wraps anything.

**Who can use the key.** Anyone who can read a key file *and* its authValue file, and open the
TPM, can use that KEK. So read access to the two files is the access control:

| File | Owner and mode |
|---|---|
| `/var/lib/hkdfguard/tpm/` | `root:hkdfguard 0750` |
| `<service>.tpmkey` | `root:<directory's group> 0440`, readable by every TPM-using service |
| `<service>.tpmauth` | `root:<service group> 0440`, the group `tpm.auth_groups` names; `root:root 0400` with none |

So other services in the directory's group can read a service's key file, but can't use its key.

#### Bus protection

On a *discrete* TPM, a separate chip on the LPC or SPI bus, `TPM2_HMAC`'s response, which is a
payload's wrapping key, crosses the motherboard. Every `TPM2_HMAC` therefore runs in a session
that authorizes the key. ESAPI and the TPM key that session's parameter encryption, and its
response HMAC, with the session key followed by the key's authValue. **Without the `.tpmauth`
file, nobody can read a wrapping key off the bus or forge one.** It is a symmetric secret, so no
public key has to be trusted for it to hold, and a quantum computer gains nothing against it.
Nothing read over the bus can prove a TPM has no bus, so every TPM is treated alike.

- The session cipher is AES-256-CFB where the TPM implements it, and AES-128-CFB where it doesn't
  (logged once). There is no fallback to an unencrypted session.
- The session is also salted to the SRK, as a second layer.
- `tpm.session_encryption` is `"on"` (the default) or `"off"`, for test harnesses only.

**Provisioning is the one classical moment.** `TPM2_Create` sends the new key's authValue, so it
can't be protected by it. It always runs in a session salted, by P-256 ECDH, to the SRK, and
`provision` refuses to create a TPM key until the SRK's Name is pinned in
`tpm.pinned_session_salt_key_name`. The pin is checked against `TPM2_CreatePrimary`'s own
response, the public area ESAPI encrypts the salt to. Someone who records a discrete TPM's bus at
provisioning, and later breaks P-256, could recover that key's authValue. Re-provisioning
issues a new one. On a firmware or virtual TPM, which has no bus,
`allow_unpinned_provisioning = true` provisions without the pin, recorded as audit event 1007.

#### Other TPM controls

- **Pinned Names.** With `tpm.require_pinned_names`, only services whose TPM **Name** is listed
  in the root-owned policy have a key, and a key file whose key has another Name is refused. That
  makes key substitution detectable, and provisioning a deliberate act by root.
- **The hierarchy.** Every key file loads under the SRK, re-created from the Owner hierarchy's
  seed. `TPM2_Clear` regenerates that seed and makes every key file unloadable, so set a lockout
  password and disable clearing. An optional owner password, named in `tpm.owner_auth_file`, is
  required to re-create the SRK; it changes no KEK.
- **Untrusted logging.** The provider refuses to run if tpm2-tss's own `TSS2_LOG` is set to
  `debug` or `trace`, levels at which tpm2-tss logs secrets.

The payload's key identifier for the TPM provider is `SHA-256(service)`, 32 bytes. It is a label
for diagnosis; the KEK is chosen by the service name.

### PKCS#11

`provision` generates a **256-bit generic secret key** on the token (`C_GenerateKey`), labelled
`hkdfguard:<service>`. Its attributes:

- `CKA_TOKEN`, `CKA_SENSITIVE` and `CKA_SIGN` set, and no other use;
- `CKA_EXTRACTABLE`, `CKA_MODIFIABLE` and `CKA_COPYABLE` cleared, so none can be relaxed later;
- `CKA_PRIVATE`, and only private objects are ever looked up, so nothing created on the token
  without the PIN is ever used.

A key found under a service's label is used only if it still has those protections, and also
`CKA_ALWAYS_SENSITIVE`, `CKA_NEVER_EXTRACTABLE` and `CKA_LOCAL`, which the token sets only on a
key it generated itself and never exposed. So an **imported key is refused**, even if it is
labelled to match. Pin each service's key by its fingerprint in `[pkcs11.pinned_keys]`; under the
production security model, `require_pinned_keys` is on by default.

The HMAC is a single-part `C_Sign` with `CKM_SHA256_HMAC`. Only the HMAC comes back: the key never
leaves the token. Every PKCS#11 token since v2.20 supports both mechanisms.

The PIN comes from a root-owned file. A PIN the token rejects stops further logins from that
process until the file changes, so a wrong PIN can't run the token's retry counter down to a
lockout. The payload's key identifier is `hkdfguard:<service>`.

### External secret

The KEK is a file the platform delivers, `dir/service`: a Kubernetes Secret, a Vault Agent sink,
a systemd credential. It holds **exactly 32 raw random bytes**, used directly as the
HMAC-SHA-256 key: not base64 or hex text, no trailing newline, not PEM or DER. Any other length is
refused, and so is an all-zero file. The library never creates or writes one.

The file must be owned by root with no access for anyone else, or `root:group 0440`, and every
folder above it must be equally locked down, except on a read-only mount. Policy **pins** each
service's key by its fingerprint, and under the production security model a service with no pin
has no KEK.

This is the one non-hardware provider for persistent keys. The key is protected by the file's
permissions and its pin, and the HMAC is computed in process memory, in buffers wiped after use.
[External secrets](../externalsecrets.md) shows how to create, fingerprint, pin and deliver one.
The payload's key identifier is `external:<service>`.

### Ephemeral

A random 32-byte key per service, generated on first use and kept only in this process. It is
used only when a policy names it, never as a fallback.

Before creating the first one, the library hardens the process: core dumps off, and the process
non-dumpable, which also stops same-user `ptrace` and `/proc/pid/mem`. It refuses to create the
key if that fails. The keys live in dedicated pages, excluded from core dumps and locked into RAM
where `RLIMIT_MEMLOCK` allows. Every DEK wrapped under an ephemeral key is unrecoverable after a
restart. The payload's key identifier is `ephemeral:<service>`.

## Wrapping

1. **Draw** a 32-byte salt and a 12-byte nonce from the operating system's RNG.
2. **Build the header:** every payload field before the ciphertext, in wire order (see the layout
   below).
3. **Ask the provider for two HMACs, in one call:**
   - the fingerprint: `HMAC(KEK, [1]_32 || "hkdfguard-kek-fingerprint-v1" || 0x00 || [256]_32)`;
   - the wrapping key: `HMAC(KEK, [1]_32 || "hkdfguard-wrap-v1" || 0x00 || u16le(len(service)) || service || header || [256]_32)`.

   On a TPM, that is one key load and two `TPM2_HMAC` commands.
4. **Seal** the DEK with AES-256-GCM under the wrapping key, with `header || fingerprint` as AAD.

The fingerprint is not in the wrapping key's context, which is what lets both blocks go to the
provider in one call. The wrapping key is keyed by the KEK, so it commits to the KEK's identity
without it.

The DEK stays in stack buffers for the whole operation; AES-GCM runs in place, so no plaintext
DEK is ever on the heap. The wrapping key, every HMAC output and the AES key schedule are held in
zeroizing buffers, wiped when they go out of scope.

## Payload layout

All integers are little-endian. `N` is the key identifier's length and `M` the ciphertext's
(always 48: the 32-byte DEK and its 16-byte tag).

| Offset | Size | Field | Notes |
|---:|---:|---|---|
| 0 | 1 | version | `1` |
| 1 | 1 | provider_type | `1` TPM2, `2` PKCS#11, `3` external secret, `5` ephemeral. `4` is unassigned and rejected. |
| 2 | 2 | key_id_len | `u16` |
| 4 | N | key_id | Provider-specific identifier, at most 144 bytes |
| 4+N | 32 | salt | Random per payload, in the wrapping key's KDF context |
| 36+N | 12 | nonce | AES-GCM nonce |
| 48+N | 4 | ciphertext_len | `u32` |
| 52+N | M | ciphertext | AES-256-GCM ciphertext, tag included |
| 52+N+M | 32 | fingerprint | The KEK's fingerprint, a fixed HMAC output |

The **header** is every field before the ciphertext (version through ciphertext_len). It is in
the wrapping key's context, and `header || fingerprint` is the AAD, so every byte except the
ciphertext is authenticated. The ciphertext's declared *length* is included, because a tamperer
could otherwise shift it. One function writes the fields for both the serialized form and the
authenticated form, so they can never drift apart.

The service name is not in the payload. It is supplied on every call, and bound into the key
through the KDF context.

Version `1` is the first released format, and it is the symmetric suite. Pre-release payloads
from the earlier ECDH construction also carried version `1`. They fail the fingerprint check
(-16) and are never decrypted.

## Unwrapping

Each step runs only if the one before it passed:

1. **Parse** the payload, checking every field and length. An unknown version is -12; anything
   truncated, extended or carrying a field no wrap produces is -10.
2. **Select the provider** the payload names, refuse it if a provider earlier in the order holds
   a key for the service (-16), and load the service's KEK from it.
3. **Compute the fingerprint and the wrapping key**, in one provider call.
4. **Compare the fingerprint** with the payload's. A mismatch is -16, before any decryption.
5. **Open with AES-256-GCM.** A tag that doesn't verify is -11.

On any failure, the caller's whole output buffer is zeroed, so no partial key material is left
behind.

## Wrapping secrets

From `0.9.2`, besides DEKs, the library wraps short **secrets**, such as a certificate's or a
vault's password, with `hkdfguard_wrap_secret` and `hkdfguard_unwrap_secret`, or the CLI's
`protect` command. The construction is the same, with two differences:

- **The label is per secret.** The wrapping key's SP 800-108 label is
  `hkdfguard-secret-v1/` followed by the secret's name, such as `vault.password`, instead of
  `hkdfguard-wrap-v1`. So a secret opens only under the same service *and* the same name: never as
  a DEK, and never as another secret. Names are 1 to 64 bytes of lowercase ASCII letters, digits,
  `.`, `_` and `-`, and are not stored in the payload.
- **The length is hidden.** A secret of 1 to 256 bytes is padded to a fixed 258-byte block
  before encryption: its length as a little-endian `u16`, the secret, then zeros. So every secret
  payload for a provider is the same size, at most 502 bytes, whatever the secret's length.

## Key files

`hkdfguard_open_file` reads a payload without unwrapping it. It refuses, as -39, a file that it,
or any folder above it up to `/`, shows could have been replaced:

- owned by someone the [security model](../separationofduties.md#linux) doesn't trust;
- writable by someone else, or group-writable other than through a deployer group;
- below a sticky, world-writable folder such as `/tmp`, `/var/tmp` or `/dev/shm`. Only a
  read-only mount is exempt.

A file whose length doesn't match its own header is -35 or -36. A file that holds what looks
like an unwrapped DEK is -37, checked in constant time without decoding the contents.

## Process hardening

`hkdfguard_harden_process` turns core dumps off (hard limit included) and marks the process
non-dumpable (`PR_SET_DUMPABLE` 0). That also stops same-user `ptrace` and reads of
`/proc/pid/mem`. The `hkdfguard` tool hardens itself before reading a DEK, and locks its memory
out of swap where it can.

## Audit

Every wrap and unwrap writes a syslog record, read with `journalctl -t hkdfguard`, with the same
event IDs as Windows and macOS. Records carry the KEK fingerprint and a SHA-256 of the payload,
never key material. A TPM key provisioned without a pinned SRK is recorded as event 1007.

## FIPS

The construction uses only NIST-approved functions: HMAC-SHA-256, the SP 800-108 KDF and
AES-256-GCM. The library itself is not FIPS 140 validated. RustCrypto is not a validated module,
and Intel PTT, AMD fTPM and SoftHSM2 are not validated devices. A FIPS claim further needs the
software cryptography from a validated module, and deployment on validated TPMs or HSMs.

## Source

The construction is in
[hkdfguard-native-linux](https://github.com/runsecure/hkdfguard-native-linux):

| File | What it holds |
|---|---|
| `src/crypto.rs` | The SP 800-108 blocks, AES-GCM, the fingerprint and secret wrapping |
| `src/payload.rs` | The payload layout |
| `src/provider/tpm2.rs`, `tpm_key_file.rs` | The TPM provider and its key files |
| `src/provider/pkcs11.rs`, `external_secret.rs`, `ephemeral.rs` | The other providers |

The decisions are recorded in
[ADR-0001: the post-quantum wrapping suite](https://github.com/runsecure/hkdfguard-native-linux/blob/main/docs/adr/0001-post-quantum-wrapping-suite.md)
and
[ADR-0002: TPM sessions keyed by the authValue](https://github.com/runsecure/hkdfguard-native-linux/blob/main/docs/adr/0002-tpm-sessions-keyed-by-authvalue.md).
[docs/why-hmac-prf.md](https://github.com/runsecure/hkdfguard-native-linux/blob/main/docs/why-hmac-prf.md)
explains the choice of an HMAC PRF, and the forgery attack that rules out ECIES and plain KEMs.
