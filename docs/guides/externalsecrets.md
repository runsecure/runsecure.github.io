---
title: External secrets
sidebar_position: 5
description: Create, fingerprint, pin and deliver the key for HkdfGuard's Linux external-secret provider, where the KEK is a 32-byte symmetric HMAC-SHA-256 key your platform mounts as a file.
---

# External secrets

On Linux, a service's KEK can be a file your platform delivers: a Kubernetes Secret, a Vault Agent
sink, a Docker Swarm secret, or a CSI Secrets Store volume. This is the **external-secret**
provider. It suits containers and hosts with no TPM or HSM.

The file *is* the KEK: **32 random bytes, used directly as an HMAC-SHA-256 key**. It is a
symmetric key, with no public half, so it is safe against a future quantum computer, like every
Linux KEK (see [the symmetric suite](cryptography/index.md#the-symmetric-suite-linux-and-windows)).
HkdfGuard never creates or writes it. You generate it, record its fingerprint and pin that in the
policy, your platform stores and delivers the key, and `hkdfguard provision` checks that what
arrived is the key you made.

:::warning Know what you're trading
A TPM or HSM key never leaves its hardware. An external secret is loaded into your application's
memory, and the HMAC that derives each wrapping key runs there. Its protection level is
`external`: it is exactly as safe as the platform that stores and delivers it. Prefer a TPM or
HSM wherever the host has one.

Whoever can read the file holds the KEK. They can unwrap the service's key files and wrap new
ones, from any host, for as long as the key is in use.
:::

:::note Coming from 0.9.0
Before `0.9.1`, an external secret was a P-256 private key in DER. That format is no longer
accepted. Generate a new 32-byte key as below, pin its new fingerprint, deliver it, and wrap the
service's DEKs again.
:::

## 1. Generate the key

On a trusted admin machine, in a private directory:

```sh
( umask 077; openssl rand -out com.company.orders 32 )
# or
( umask 077; head -c 32 /dev/urandom > com.company.orders )
```

- **`umask 077`** makes the file owner-only (`0600`) from the moment it's written.
- **Name the file after the service.** The provider looks for the file named exactly like the
  service, `com.company.orders`.

### What the provider accepts

| Contents | Accepted |
|---|---|
| Exactly 32 raw random bytes | **Yes** |
| Base64 or hex text of the key | **No.** The mounted file must hold the binary bytes. |
| 32 bytes followed by a newline (33 bytes) | **No.** `echo` adds one. Write it with `openssl rand` or `head -c`. |
| All zeros | **No** |
| PEM or DER of any kind, including a P-256 key from `0.9.0` | **No** |

The bytes are used exactly as stored, with nothing trimmed. Any other length is refused with an
error that gives the length.

Stores that hold text, such as a Kubernetes Secret's `data` or a Vault KV entry, take the
32 bytes base64-encoded, as they require. The file mounted on the host must be the 32 raw bytes
again, not the base64.

## 2. Compute its fingerprint

On the same machine, before the key goes anywhere:

```sh
printf '\0\0\0\001hkdfguard-kek-fingerprint-v1\0\0\0\001\0' \
    | openssl dgst -sha256 -mac HMAC \
        -macopt hexkey:$(od -An -v -tx1 com.company.orders | tr -d ' \n') \
    | awk '{print $NF}'
```

The output is 64 hex characters. It works with OpenSSL 3 and with LibreSSL, the `openssl` macOS
ships. Record it with the service's deployment records: you pin it in the policy in the next
step, and every later check compares against it. [Fingerprints](#fingerprints) explains the
value and the other places it appears.

## 3. Pin the fingerprint in the policy

The [file rules](#file-rules) limit who could have written the key: root, the service's user, or
anything else that mounts the same volume read-write, such as a secrets sidecar or a shared
`emptyDir`. They can't tell whether the key is the one *you* generated. Any of those writers could
put a valid key of its own in the mount before the real one arrives, and the library would use it.

**Pinning closes that gap.** List each service's fingerprint in `/etc/hkdfguard/policy.toml`, and
the provider refuses any other key for that service:

```toml
[selection]
mode = "require"
provider = "external-secret"

[external_secret]
dir = "/run/secrets/hkdfguard"
require_pinned_keys = true           # a service with no pin has no KEK here

[external_secret.pinned_keys]
"com.company.orders"   = "<64 hex chars>"
"com.company.payments" = ["<old 64 hex chars>", "<new 64 hex chars>"]   # a list while rotating
```

- **A key whose fingerprint isn't pinned for its service is refused**, as an error, so the library
  never moves on to another provider.
- **`require_pinned_keys`** makes the pins an allowlist: a service not listed has no KEK. It is on
  by default under the production security model, and off by default under the developer model.
  Keep it on in production.
- **Quote service names**, as in `[tpm.pinned_names]`. Unquoted dots would make nested tables.
- **The fingerprint isn't secret.** It can live in the policy wherever you keep and review it.
- A pin that isn't 64 hex characters, an empty list, or a service listed twice makes the policy
  invalid.

## 4. Deliver it

The provider reads `dir/service-name`. `dir` is `external_secret.dir` in the policy. When the
policy doesn't set one, it is the first of these that exists:

```text
/var/run/secrets/hkdfguard
/run/secrets/hkdfguard
/vault/secrets/hkdfguard
/mnt/secrets-store/hkdfguard
```

Name it in the policy, as above.

### File rules

The provider refuses the file, with an error rather than "not provisioned", unless:

- **it is owner-only:** owned by root, mode `0400` or `0600`. A root-owned file may also be
  readable by its group, `root:group 0440`, which is how a non-root service reads it. Never by
  others. A file owned by the service's own user is accepted only under the developer security
  model, or when the policy pins the service's key.
- **it is a regular file.** Symbolic links are followed, as Kubernetes Secret volumes need, but
  only while they stay inside the mount.
- **nobody else can write the mount:** the mount directory and every directory above it must be
  owned as the file must be, and not writable by group or others. Nothing under `/tmp`,
  `/var/tmp` or `/dev/shm`. A **read-only** mount is the one exception, which is why a Kubernetes
  Secret volume, mode `1777` but read-only, passes. A disk-backed `emptyDir`, mode `0777`, is
  refused even read-only.

A file that is present but breaks a rule is always an error, so a broken mount never falls through
to a weaker provider.

### Settings per platform

| Platform | Setting |
|---|---|
| Kubernetes `Secret` volume | `defaultMode: 0400`. A non-root pod also sets `fsGroup`, and the kubelet then makes the file `root:fsGroup 0440`. |
| Vault Agent template or sink | `perms = "0400"` |
| Docker Swarm secret | `mode: 0400`. The default, `0444`, is refused. |
| CSI Secrets Store | `defaultMode`, or the file permission, in the `SecretProviderClass` |
| systemd `LoadCredential=` | Already `0400` and root-owned |

### Kubernetes

Create the Secret from the raw key file. `kubectl` base64-encodes it into the manifest, and the
volume gives back the exact 32 bytes:

```sh
kubectl create secret generic hkdfguard-orders --from-file=com.company.orders=./com.company.orders
```

Never put the key under `stringData:`, which holds text, not bytes. Mount the Secret on its own:

```yaml
spec:
  securityContext:
    runAsUser: 10001
    fsGroup: 10001            # a non-root pod reads the root-owned file through its group
  volumes:
    - name: hkdfguard-kek
      secret:
        secretName: hkdfguard-orders
        defaultMode: 0400     # the kubelet makes it root:10001 0440 with fsGroup set
  containers:
    - name: orders
      volumeMounts:
        - name: hkdfguard-kek
          mountPath: /run/secrets/hkdfguard
          readOnly: true
```

Keep **one Secret per service**, mounted only by the pods meant to hold it. Any process that can
read the file can unwrap that service's DEKs. With pinning on, also check every container that
mounts the volume read-write: each one is a writer the pin protects you from.

## 5. Provision

On the host or in the container, run `provision` for the service. With an external secret it
creates nothing: it reads the file, checks it against the file rules and its pin, and prints the
KEK's fingerprint.

```sh
sudo hkdfguard provision -sn com.company.orders
# KEK already provisioned for service "com.company.orders"; verified, nothing to do
# fingerprint: c5e2...dbb0 -- confirm it matches ...
```

With `require_pinned_keys` on and no pin for the service, `provision` refuses, and prints the policy
line for the key that is **mounted now**:

```text
error: ... external_secret.require_pinned_keys is on and service "com.company.orders" has no pinned
key. The key mounted for it has fingerprint 661d...5085. If that is the key you generated, add this
to the policy file and run provision again:
  [external_secret.pinned_keys]
  "com.company.orders" = "661d...5085"
```

That line tells you which key is in the mount, not which key you generated. Use it only to confirm
the fingerprint you computed in step 2, never in place of it.

Then wrap DEKs and use them exactly as with any other provider: see the
[Linux guide](gettingstarted/linux.md#6-wrap-a-dek-into-a-key-file).

## 6. Back it up, clean up, and rotate

- **Back it up in your secret manager.** It is the KEK. If it is lost or changed, every DEK wrapped
  under it is unrecoverable, and payloads wrapped earlier fail with a fingerprint mismatch (-16).
- **Delete the working copy** from the admin machine once it is delivered and backed up. Overwriting
  a file with `shred` doesn't reliably erase it on SSDs or copy-on-write filesystems, so generate
  it somewhere you trust in the first place: an encrypted disk, or a RAM-backed directory.
- **To rotate a service's key**, generate the new key and compute its fingerprint, then:
  1. add the new fingerprint to the service's pin, as a list beside the old one;
  2. deliver the new key;
  3. re-wrap the DEKs the service still needs under it. A DEK wrapped under the old key stops
     unwrapping as soon as the new key replaces it in the mount;
  4. remove the old fingerprint.

  Alternatively, provision a new, versioned service name, such as `com.company.orders.v2`, which
  lets the old and new keys exist side by side. `hkdfguard retire` refuses external-secret keys:
  remove an old one where your platform manages it, once nothing needs it.

## Fingerprints

A KEK's **fingerprint** is one HMAC-SHA-256 output of the key over a fixed input, a NIST
SP 800-108 counter-mode block:

```text
fingerprint = HMAC-SHA-256(KEK, [1]_32 || "hkdfguard-kek-fingerprint-v1" || 0x00 || [256]_32)
```

It is shown as 64 hex characters. It isn't secret and reveals nothing about the key. It names
*which* key a service uses, so it lets you check, at every step, that the key is the one you made:

| Where | How |
|---|---|
| The key you generated | Compute it with OpenSSL, below |
| The key the policy allows | `[external_secret.pinned_keys]` |
| The KEK the host actually uses | `hkdfguard provision` prints it |
| The KEK a DEK was just wrapped under | `hkdfguard wrap` prints it |
| The KEK a key file was wrapped under | The last 32 bytes of the key file |

All of these agree for the same key. Record the first; pin it; compare the others with it.

### From the key file

```sh
printf '\0\0\0\001hkdfguard-kek-fingerprint-v1\0\0\0\001\0' \
    | openssl dgst -sha256 -mac HMAC \
        -macopt hexkey:$(od -An -v -tx1 com.company.orders | tr -d ' \n') \
    | awk '{print $NF}'
```

`printf` writes the fixed input: the counter `00000001`, the label, a zero byte, and the output
length `00000100`, 256 bits. `od` turns the key file into hex for `-macopt hexkey:`. The result is
the fingerprint, ready to paste into `pinned_keys`.

The key's hex appears briefly in the `openssl` command line, which other processes on the same
machine can read. Run this only on the trusted machine where you generated the key.

### From a key in a Kubernetes Secret

Read it back from the cluster, to check what was actually stored:

```sh
printf '\0\0\0\001hkdfguard-kek-fingerprint-v1\0\0\0\001\0' \
    | openssl dgst -sha256 -mac HMAC -macopt hexkey:$(
        kubectl get secret hkdfguard-orders -o jsonpath='{.data.com\.company\.orders}' \
            | base64 -d | od -An -v -tx1 | tr -d ' \n') \
    | awk '{print $NF}'
```

This decodes the key on your machine, so run it only where you would handle the key anyway.

### From a wrapped key file

A Linux key file ends with the fingerprint of the KEK it was wrapped under, so you can check a key
file without the key:

```sh
tail -c 32 /etc/myapp/keys/myapp.v1.key | xxd -p -c 32
```

It must match the service's fingerprint. If it doesn't, the key file was wrapped under a different
KEK, and unwrapping it fails with status -16.

### Pin it when wrapping, too

The policy pin stops the host from *using* the wrong key. `wrap --fingerprint` stops a deployment
from *committing* a DEK to the wrong key: it writes nothing unless the DEK was sealed to the key
you name:

```sh
head -c 32 /dev/urandom | base64 | sudo hkdfguard wrap -kf /etc/myapp/keys/myapp.v1.key \
    -sn com.company.orders --dek-stdin -fp <64 hex chars>
# fingerprint: c5e2...dbb0 (confirmed)
```

On a mismatch it reports `fingerprint mismatch for service "com.company.orders": the service's KEK
is ..., not ...`, and writes nothing.

## Troubleshooting

`hkdfguard provision` names the reason for every refusal:

| Message contains | Cause | Fix |
|---|---|---|
| `external secret is N bytes; it must be exactly 32 raw random bytes` | The file is base64 or hex text, has a trailing newline, or is an old P-256 key in PEM or DER | Decode text to raw bytes where it is mounted, or generate a new key as in [step 1](#1-generate-the-key) and pin its fingerprint |
| `has fingerprint ..., which is not the one pinned in policy` | The mounted key isn't the one `pinned_keys` names. Something else wrote the mount, or the key was rotated without its fingerprint being added first. | Check every container that mounts the volume read-write. Pin a new fingerprint only once you've confirmed where the key came from. |
| `require_pinned_keys is on and service ... has no pinned key` | The service isn't in `[external_secret.pinned_keys]` | Compare the printed fingerprint with the one you computed in step 2, then add the line |
| `policy pins an external secret for this service ..., but none is mounted` | The service's key is pinned, but no file for it is mounted | Mount the secret, or remove the service's pin if it no longer uses one |
| `pinned_keys[...] is not valid hex`, or `is ... bytes, expected 32` | A pin isn't 64 hex characters | Paste the fingerprint exactly as computed |
| `permissions too broad` | The file is readable or writable by group or others, beyond `root:group 0440` | Set the platform's mode, as in [Settings per platform](#settings-per-platform) |
| `owned by uid ..., which is not an allowed owner` | The file isn't owned by root, under the production model, and the service's key isn't pinned | Deliver it root-owned, or pin the service's key |
