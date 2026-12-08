---
title: macOS key wrapper
sidebar_label: macOS
sidebar_position: 2
description: The exact cryptographic construction and payload format of HkdfGuard's macOS key wrapper over the Secure Enclave, including the default ML-KEM-1024 hybrid suite.
---

# macOS key wrapper

`libhkdfguard.dylib` wraps a 32-byte DEK under a KEK that lives in the Mac's **Secure Enclave**.
CryptoKit does every primitive. Every payload is exactly **125 bytes**, whichever suite wrapped
it.

The Secure Enclave holds only asymmetric keys, so macOS can't use the
[symmetric suite](index.md#the-symmetric-suite-linux-and-windows) that Linux and Windows use.
Instead, a KEK has one of two **suites**:

| | ML-KEM-1024 hybrid (suite `0x02`) | P-256 (suite `0x01`) |
|---|---|---|
| Provisioned | **By default**, on macOS 26 and later | Only when the policy sets `KekSuite` to `P-256` |
| Enclave keys | An ML-KEM-1024 key and a P-256 key-agreement key | A P-256 key-agreement key |
| The secret | `K`, one per KEK, from decapsulating a stored ciphertext, **and** `Z`, one per payload, from ECDH. The wrapping key needs both. | `Z`, one per payload, from ECDH |
| Against a quantum computer that has seen the public keys | It can recover the P-256 private key, but nothing that gives `K` | It recovers the private key, and with it every payload |
| Enclave operations per wrap or unwrap | Two | One |
| Fingerprint | `SHA-256(ML-KEM public key \|\| stored ciphertext \|\| 0x04 \|\| X \|\| Y)` | `SHA-256(0x04 \|\| X \|\| Y)` |

A KEK's suite is fixed when it is provisioned. To change a service's suite, you retire its KEK
and provision a new one: see [Moving to post-quantum KEKs](#moving-to-post-quantum-keks).

## The KEK

Each KEK's private keys are generated inside the Secure Enclave. They can only be *used* there,
never extracted. What is stored outside the enclave is the enclave's opaque, device-bound
reference to each key: its data representation.

An **ML-KEM-1024 KEK** is two enclave keys plus one ciphertext:

- an ML-KEM-1024 key (FIPS 203; the public key is 1568 bytes);
- a 1568-byte ciphertext, **encapsulated to that key once, at provisioning**. The library checks
  that decapsulating it gives back the secret just encapsulated, then drops the secret. From then
  on, only decapsulating the stored ciphertext in the enclave recovers `K`;
- a P-256 key-agreement key, used exactly as the P-256 suite uses its KEK.

A **P-256 KEK** is a `SecureEnclave.P256.KeyAgreement.PrivateKey`.

| | User-scoped (development mode) | Machine-scoped (production mode) |
|---|---|---|
| Stored in | A keychain item: the login keychain (legacy mode), or the data-protection keychain under an access group | A KEK file, `/Library/Application Support/HkdfGuard/keks/<service>.kek`, owned by root, mode `0640` to the service's runner group |
| Usable | While the user's keychain is unlocked (`kSecAttrAccessibleWhenUnlockedThisDeviceOnly`) | After the first unlock since boot (`kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly`), from LaunchDaemons only |
| Access control | `privateKeyUsage` only: no user-presence or biometric prompt | The KEK file's permissions, plus the Secure Enclave binding the keys to the system context that created them |
| Leaves the device | Never. Not synchronized to iCloud; no backup or restore carries it. | Never |

Creating a key is explicit: only `hkdfguard_create_kek` creates one. Every wrap and unwrap
requires an existing key, and fails with -17 otherwise. An application can read a KEK's suite
with `hkdfguard_kek_suite` (`1` for P-256, `2` for ML-KEM-1024); `hkdfguard status` prints it.

### The fingerprint

The fingerprint identifies which KEK wrapped a payload. It is the first 32 bytes of every
payload, and it is what you record at provisioning.

- **ML-KEM-1024:** SHA-256 of the raw 1568-byte ML-KEM public key, the 1568-byte stored
  ciphertext, and the P-256 public key in uncompressed SEC1 form (`0x04 || X || Y`). All three
  are fixed-length, so the split is unambiguous.
- **P-256:** SHA-256 of `0x04 || X || Y` (CryptoKit's x963 representation).

The two inputs are 3201 and 65 bytes long, so no KEK of one suite can have the fingerprint of a
KEK of the other.

The stored ciphertext is part of the KEK's identity. The same enclave keys with a different
ciphertext give a different `K`, and ML-KEM decapsulation never fails on a wrong ciphertext: it
just returns a different secret. Covering the ciphertext in the fingerprint means a ciphertext
that was swapped or damaged in storage shows up as a **different KEK**, never as the same KEK
quietly deriving other keys:

- The keychain item and the KEK file both record the fingerprint beside the ciphertext. If the
  two don't match, the KEK is -19 (`KEK_INVALID`) and is never loaded.
- That record catches damage, not someone who can rewrite the store, since they can record a
  matching fingerprint. The fingerprint in each payload, and the one you recorded at
  provisioning, are what catch a substituted KEK: the payload's check fails with -16.

## Wrapping

1. **Draw** a 32-byte salt and a 12-byte nonce from `SecRandomCopyBytes`.
2. **Build the header:** `fingerprint || suite || salt || nonce`, where the suite byte is the
   KEK's: `0x02` or `0x01`.
3. **Hash the salt to a P-256 point** `H`, with RFC 9380 hash-to-curve, suite
   `P256_XMD:SHA-256_SSWU_RO_`. The domain separation tag names the suite:
   - `0x02`: `"HkdfGuard-payload-ECDH-point-V01-CS02-with-P256_XMD:SHA-256_SSWU_RO_"`
   - `0x01`: `"HkdfGuard-payload-ECDH-point-V01-CS01-with-P256_XMD:SHA-256_SSWU_RO_"`
4. **Compute the per-payload secret:** the Secure Enclave computes `Z = ECDH(P-256 key, H)`.
5. **Derive the wrapping key** with HKDF-SHA512. Both suites use the same `info`:

   ```text
   info = "hkdfguard-wrap-v1:" || u16le(len(service)) || service || header
   ```

   - **Suite `0x01`:** `K_wrap = HKDF-SHA512(ikm = Z, salt = salt, info, 32 bytes)`.
   - **Suite `0x02`:** the enclave also decapsulates the stored ciphertext to recover `K`. The two
     secrets are chained, the way TLS 1.3's key schedule combines its secrets:

     ```text
     S      = HKDF-SHA512(ikm = Z, salt = salt, info, 64 bytes)
     K_wrap = HKDF-SHA512(ikm = K, salt = S,    info, 32 bytes)
     ```

     HKDF's extract step is HMAC keyed by the salt, so `K_wrap` stays secret as long as **either**
     `Z` or `K` does.
6. **Seal** the DEK with `AES.GCM.seal`, the nonce above and the header as authenticated data.
   The DEK is sealed straight from the caller's buffer, without a copy.

The secrets stay inside CryptoKit's `SharedSecret` and `SymmetricKey` types; none of them is copied
into a plain buffer by the library.

## Why the hybrid, and what it gives up

### Only this Mac can create a payload

Both suites keep the property every HkdfGuard platform has: **only code that can use the KEK can
create a payload**, not just open one.

- **P-256:** nobody knows the private key of a point that came out of a hash, so `Z` can only be
  computed with the KEK's private key, inside the enclave. Knowing the KEK's public key is not
  enough. That is the difference from ECIES or HPKE base mode, where anyone holding the public key
  can encrypt to it, and so could write a key file that unwraps to a DEK of their choice.
- **ML-KEM-1024:** `K` came from one encapsulation, made at provisioning and then dropped. The
  public key lets anyone encapsulate a secret *of their own*, not recover `K`. So neither the
  public key nor the stored ciphertext needs to stay secret. The suite's P-256 half adds the
  P-256 property on top: every payload also needs a `Z` only the enclave can compute.

### What each suite gives up

**P-256** gives each payload its own point, so `Z` is unique to the payload. A `Z` captured from
memory opens that one payload, and still lets nobody create a new one. What it can't survive is a
quantum computer that has seen the KEK's public key: Shor's algorithm turns the public key into
the private key, and that opens every payload ever wrapped under the KEK, offline, without this
Mac. No payload or fingerprint carries the public key, but a P-256 machine KEK file holds it in
the clear, and so does every backup or snapshot of that file.

**ML-KEM-1024** has one `K` per KEK, not one per payload. That is what keeps the payload at 125
bytes, and it means `K` passes through the process on every wrap and unwrap. On its own, a `K`
captured once would open every payload under the KEK and let its holder create new ones, until
the KEK was retired. The P-256 half is there to stop that: each payload's key also needs that
payload's `Z`, which takes this Mac's Secure Enclave every time. So a captured `K` is worth
nothing without the enclave, and a captured `Z` opens one payload.

What the hybrid gives up: against a quantum computer the P-256 half adds nothing, so there `K` is
all that stands. An attacker who has **both** captured `K` from this Mac's memory **and** can
break P-256 opens every payload under the KEK. Either one alone opens none. The alternative that
removes the shared `K`, a fresh encapsulation per payload with an ML-DSA signature to keep
payloads unforgeable, would make every payload about 4.5 KB.

## Payload layout

| Offset | Size | Field | Notes |
|---:|---:|---|---|
| 0 | 32 | KEK fingerprint | See [The fingerprint](#the-fingerprint) |
| 32 | 1 | Suite | `0x02`: ML-KEM-1024 with P-256. `0x01`: P-256. Always the suite of the KEK that wrapped it. |
| 33 | 32 | Salt | Random per payload: hashed to the ECDH point, and HKDF's salt |
| 65 | 12 | Nonce | AES-GCM nonce |
| 77 | 32 | Ciphertext | The AES-256-GCM encrypted DEK |
| 109 | 16 | Tag | AES-GCM tag |

The **header** is bytes 0 to 76: everything before the ciphertext, nonce included. It is bound
into the key through HKDF's `info`, together with the service name, and checked by the tag as
AAD. So neither the fingerprint nor the suite byte can be rewritten, and the two suites never
derive the same key. A payload sealed for one service can't be opened under another, even if
both somehow resolved to the same KEK.

The suite byte is dispatched at parse time, before any keychain or enclave work, which is how a
future construction can be added without a new file format.

## Unwrapping

Each step runs only if the one before it passed:

1. **Check the length and output capacity.** The payload must be exactly 125 bytes (-10
   otherwise), and the output buffer must hold 32 bytes. Both are checked before the keychain or
   enclave is touched, so a sizing call costs nothing, and a DEK is never decrypted for a caller
   who can't receive it.
2. **Check the suite byte.** Anything but `0x01` or `0x02` is -12: a payload from a different
   build, not tampering. Under the policy's `RequirePostQuantum`, a `0x01` payload is -12 too.
3. **Load the KEK** from the keychain or KEK file, for the lowercased service name. An ML-KEM KEK
   on a macOS before 26 is -18.
4. **Compare the fingerprint** with the KEK's. A mismatch is -16, with no enclave work spent.
   That includes a payload of the other suite, since no KEK of one suite has the other's
   fingerprint.
5. **Recompute the secrets in the Secure Enclave:** `Z`, and for suite `0x02` also `K`. If the
   enclave refuses the key agreement or the decapsulation (for example, a locked session), that
   is -5: a fact about this machine, not about the payload.
6. **Open with AES-256-GCM.** A tag that doesn't verify is -11: the payload was altered, or sealed
   for a different service. The right fingerprint with the other suite's byte can only be an
   alteration, so it ends here as -11.

On any failure, every byte of the caller's output buffer is zeroed.

## Choosing the suite

Two policy settings choose the suite. They apply to every service, user-scoped and
machine-scoped alike, and a policy may hold only them.

| Setting | Values | Without it |
|---|---|---|
| `KekSuite` | `ML-KEM-1024` or `P-256` | `ML-KEM-1024`, also with no policy at all |
| `RequirePostQuantum` | A boolean (`<true/>` or `<false/>`, not `<integer>`) | `false` |

```xml
<dict>
  <!-- The opt-in to classical KEKs, for example on Macs before macOS 26: -->
  <key>KekSuite</key><string>P-256</string>
</dict>
```

- **`KekSuite`** is what `hkdfguard_create_kek` and `hkdfguard provision` create. A Mac that
  can't create that suite fails with -3 (`PROVIDER_UNAVAILABLE`) and logs why. It **never quietly
  creates a P-256 KEK instead**, so the default can't silently mean nothing. The setting doesn't
  touch existing KEKs: a KEK keeps the suite it was provisioned with.
- **`RequirePostQuantum`** refuses what is left of P-256: a P-256 KEK can't wrap or be
  provisioned (-18), and a `0x01` payload can't be unwrapped (-12). Its existence, fingerprint
  and suite can still be read, so `hkdfguard status` shows it, flagged, and `hkdfguard retire`
  removes it.
- `KekSuite` set to `P-256` together with `RequirePostQuantum` set to `true` contradict each
  other, and make the policy invalid (-9).

:::warning Macs before macOS 26
ML-KEM-1024 in the Secure Enclave needs macOS 26 or later. On an older Mac, provisioning under
the default policy fails with -3. Set `KekSuite` to `P-256` to provision there, knowing those
KEKs are not post-quantum, and move them once the Mac is upgraded.
:::

### Moving to post-quantum KEKs

A KEK's suite can't change, so a P-256 service moves by rotation:

1. Make sure the policy provisions ML-KEM-1024 (no `KekSuite`, or `ML-KEM-1024`), on macOS 26 or
   later.
2. `hkdfguard retire` the old KEK, `hkdfguard provision` a new one, and wrap the service's DEKs
   again under it. To keep the old payloads readable while the new ones go out, provision under a
   new service name and retire the old one last.
3. Once no service has a P-256 KEK left (check with `hkdfguard status`), set `RequirePostQuantum`
   so none can come back.

Retiring a P-256 KEK also matters for its backups: a machine KEK file, and every snapshot of it,
holds the P-256 public key that a future quantum computer could turn into the private key.

## Key files

`hkdfguard_open_file` reads a 125-byte payload without touching the keychain or the enclave, and
validates its structure:

- a fingerprint of all zeros, or a suite byte that is neither `0x01` nor `0x02`, is -38;
- a file that holds what looks like an unwrapped DEK (raw, hex or base64) is -37. That check runs
  in constant time, and never decodes the contents.

It refuses, as -39:

- a file reached through a symbolic link;
- a file owned by anyone other than the reading user or root, or writable by anyone else;
- a file with an access control list that lets someone else change it;
- a file in a folder, anywhere up to `/`, that someone else can add to, remove from or rename
  entries in;
- a file on a volume mounted with ownership ignored, such as a user-mounted disk image.

### KEK storage formats

| Store | P-256 KEK | ML-KEM-1024 KEK |
|---|---|---|
| Keychain item | The Secure Enclave key blob | Magic `HKGQ`, format 3, the suite byte, the 32-byte fingerprint, the ML-KEM blob, the stored ciphertext and the P-256 blob |
| Machine KEK file | Format 1: the public key and the Secure Enclave key blob | Format 3: the suite, the 32-byte fingerprint, the ML-KEM blob, the stored ciphertext and the P-256 blob, and no public key |

A format 2 KEK file, from a build before the suite became a hybrid, is not read: it
reports -19, and `hkdfguard retire --corrupt` removes it. `status` and `retire` read the
fingerprint from the stored KEK without using the Secure Enclave.

## Process hardening

`hkdfguard_harden_process` turns core dumps off (`RLIMIT_CORE` 0, hard limit included) and denies
debugger attachment (`PT_DENY_ATTACH`).

On macOS, what really stops another process of the same user from reading memory is the *host
executable's* code signature: the Hardened Runtime without `get-task-allow` or the `DYLD_*`
entitlements. The library checks that signature but can't change it. The strict form fails unless
the signature is protected; otherwise a weak signature is only logged. For the ML-KEM suite this
is what protects `K` while it passes through the process.

## Audit

Every wrap and unwrap writes a record to the unified log, subsystem `com.hkdfguard`, category
`audit`, with the same event IDs as Windows and Linux. Records carry the KEK fingerprint and a
SHA-256 of the payload, never key material. A payload with an unknown suite, or a `0x01` payload
refused under `RequirePostQuantum`, is logged as event 2003 (`PAYLOAD_UNSUPPORTED`).

## Not on macOS yet

- **The symmetric suite.** Linux and Windows wrap under an HMAC-SHA-256 KEK. The Secure Enclave
  can't hold one, so macOS payloads use the suites above.
- **Secret wrapping.** Linux's `hkdfguard_wrap_secret`, `hkdfguard_unwrap_secret` and
  `hkdfguard_open_secret_file` are not implemented on macOS yet.

Payloads never move between platforms anyway: moving a service to another platform means
wrapping its DEKs again there, under that host's KEK.

## Source

The construction is in [hkdfguard-native-mac](https://github.com/runsecure/hkdfguard-native-mac):

| File and function | What it does |
|---|---|
| `HkdfGuardKEK.swift`: `KEMKEK`, `KEK.wrappingKey` | The two KEK types, their fingerprints, and the wrapping-key derivation for each suite |
| `HkdfGuardKEK.swift`: `newMLKEM1024KEK` | Generates the ML-KEM-1024 and P-256 enclave keys, and encapsulates once |
| `HkdfGuardNativeMacOS.swift`: `payloadECDHPoint`, `wrappingKeyInfo` | The salt-to-point hash with each suite's DST, and HKDF's `info` |
| `HkdfGuardNativeMacOS.swift`: `sealDek` | Builds and seals the payload |
| `HkdfGuardHashToCurve.swift` | RFC 9380 hash-to-curve for P-256 |
| `HkdfGuardKeychain.swift`, `HkdfGuardMachineKEK.swift` | The keychain item and KEK file formats |
| `HkdfGuardPolicy.swift` | `KekSuite` and `RequirePostQuantum` |
