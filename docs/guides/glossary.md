# Glossary

- **DEK** (data encryption key): 32 random bytes that encrypt your application's data. On disk
  it exists only wrapped under a KEK, in a key file.
- **Deployer**: under the production security model, the role that wraps DEKs into key files the
  application will trust. See [Separation of duties](separationofduties.md).
- **Fingerprint**: a public value that identifies a KEK, 64 hex characters. On Linux and for
  Windows payload version 2, it is a fixed HMAC-SHA-256 output of the KEK; for a classical KEK, the
  SHA-256 of its public key. `hkdfguard provision` prints it; record it, so you can tell if the KEK
  under a service name is ever replaced.
- **HKDF**: HMAC-based Extract-and-Expand Key Derivation Function (RFC 5869).
- **HMAC-SHA-256**: the keyed hash that a Linux or Windows KEK computes to derive each payload's
  wrapping key. It is symmetric, so a quantum computer can't break it.
- **KEK** (key encryption key): a per-service key held by the TPM, Secure Enclave or HSM. It can
  be used there, but never read out. On Linux and Windows it is, by default, a symmetric
  HMAC-SHA-256 key; on macOS, an ML-KEM-1024 key paired with a P-256 key.
- **Key file**: a file holding one wrapped DEK, written by `hkdfguard wrap`. Only the machine that
  wrote it can unwrap it.
- **Post-quantum**: safe against an attacker with a large quantum computer, which could break
  P-256 and RSA. Every platform's default construction is post-quantum. See
  [Cryptography](cryptography/index.md#post-quantum-by-default).
- **Provision**: create a service's KEK, with `hkdfguard provision`. The only step that creates
  one.
- **Retire**: permanently delete a service's KEK, with `hkdfguard retire`. Every DEK wrapped under
  it becomes unrecoverable.
- **SP 800-108**: NIST's key derivation in counter mode. Linux and Windows derive each payload's
  wrapping key with it, using HMAC-SHA-256 keyed by the KEK.
- **Service name**: the name of a KEK, such as `com.example.orders`: 1 to 128 ASCII letters,
  digits and dots, case-insensitive. A public identifier, not a secret.
- **Wrap / unwrap**: encrypt a DEK under a KEK, and decrypt it again.
