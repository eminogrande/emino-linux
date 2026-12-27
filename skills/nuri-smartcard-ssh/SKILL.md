---
name: nuri-smartcard-ssh
description: Restore and troubleshoot existing Nuri FIDO2 ECDSA-SK SSH credentials on native Linux. Use after an OS reinstall or when moving card SSH to a new machine, and for missing libfido2, macOS -dynamiclib build errors, NO_DEVICE, contact versus NFC reader issues, stale provider paths, local signature tests, and safe no-op SSH checks. Recovery never enrolls, resets, provisions, or generates replacement credentials.
metadata:
  created: "2026-12-14"
  verified: "2026-12-16; Omarchy Linux 7.3.6 (FIDO2 ecdsa-sk), Debian 13 trixie Linux 6.12 (PIV opensc-pkcs11 2026-12-15; FIDO2 ecdsa-sk handle sign + remote publickey SSH 2026-12-16)"
---

# Nuri smartcard SSH recovery on native Linux

Read the full [Emino Linux Nuri recovery guide](../../docs/nuri-smartcard-ssh.md)
and the canonical
[Nuri SSH security boundary](https://github.com/nuri-com/nuri-passkey-prf-smartcard/blob/main/docs/ssh-smartcard.md#security-boundary)
before signing.

Use this skill for existing credentials. A first-ever enrollment is a separate,
explicit operation, not a recovery technique.

## Non-negotiable safety

1. During recovery, **do not enroll, reset, provision, reflash, install/delete
   applets, generate/import keys, change PINs, or guess PINs**.
2. **Distinguish the SSH applets:** the custom FIDO2 `ecdsa-sk` provider is the
   PIN-less/UV-less SSH path used by the existing paymentrequired.com-style access.
   It requests user presence but the bridge synthesizes the UP flag and discards
   OpenSSH's PIN argument. PIV via `opensc-pkcs11.so` is a separate key path and
   may request PIV authorization. Never use PIV troubleshooting to explain FIDO2
   behavior, or vice versa.
3. **The FIDO2 private file is not a normal private scalar.** For this provider it
   contains the OpenSSH security-key wrapper and the non-resident credential handle
   needed by the card. The matching `.pub` file contains only the public key, but
   keep both: OpenSSH uses the private file plus handle to sign, while the `.pub`
   file identifies the credential and is needed to authorize the same key on a
   server. Never reconstruct either file from a remembered fingerprint.
4. **Search authorized private backups before stopping:** inspect private backup
   repositories and offline backups by filenames and public-key fingerprints only;
   never print or paste the private file contents. A private backup may contain
   several old candidates, so compare each `.pub` fingerprint to the target
   server's authorized keys. The matching private file and `.pub` must be restored
   as a pair with modes `0600` and `0644`.
5. Never run `ssh-keygen -t ecdsa-sk` to replace an existing handle. Restore the
   exact handle and `.pub` file from an authorized private backup.
6. The card and wrapped credential handle are both required for non-resident FIDO2.
   Preserve private handles with mode `0600`; never publish them or print contents.
7. Confirm the expected card CPLC serial and `FIDO2` applet with read-only
   inventory. A generic NFC ATR is not unique identification.
8. A signature test can advance the authenticator counter. Use only an existing
   credential for the user's authorized SSH goal.
9. Card availability is not fresh human approval. The FIDO2 bridge does not
   guarantee a fresh touch, PIN, or fingerprint. Remove the card when signing must
   stop.
10. Keep private hosts, card serials, handles, PINs, and server transcripts out of
   public repos and logs.

## Recovery workflow

### 1. Check host dependencies and PC/SC

```sh
uname -a
ssh -V
systemctl status pcscd.socket --no-pager
```

Required: compiler, Python 3.10+ with venv/pip, PC/SC and development headers when
needed, CCID driver, OpenSSH with `ecdsa-sk`, and `libfido2` runtime.

Verified Omarchy packages:

```sh
omarchy pkg add pcsclite ccid pcsc-tools libfido2
sudo systemctl enable --now pcscd.socket
```

Debian 13 (trixie) packages (host stack, read-only inventory, and provider build
verified 2026-12-14; existing-handle sign, independent verify, and one
existing-server `publickey` no-op login verified 2026-12-16 with OpenSSH `10.0p2`
and OMNIKEY 5422 contactless behind a USB-C hub):

```sh
sudo apt-get update
sudo apt-get install -y pcscd libccid pcsc-tools libpcsclite-dev \
  libfido2-1 python3-venv python3-pip python3-dev swig build-essential
sudo systemctl enable --now pcscd.socket
```

On slow links where `pyscard` times out downloading a `swig` wheel inside pip build
isolation, install `setuptools` from `/usr/share/python-wheels` and run pip with
`--no-build-isolation` so it uses system `swig` directly.

On another distro, use equivalent packages and its service manager. If systemd uses
`pcscd.service` instead of socket activation, follow the distro's path. Label that
environment unverified until tested.

OpenSSH's `ssh-sk-helper` needs `libfido2.so.1` even with this custom provider.
A missing-library error is a host dependency problem, not a reason to provision.

### 2. Prepare source and identify the card read-only

```sh
git clone https://github.com/nuri-com/nuri-passkey-prf-smartcard.git
cd nuri-passkey-prf-smartcard
scripts/run-card-python.sh -c 'import fido2, smartcard'
scripts/run-card-python.sh scripts/card-readers.py --json
```

If a dual-interface reader has an unresponsive contact slot but working NFC, use
the interface that passes inventory. Do not reset or reflash in response.

A reader behind a USB-C hub can enumerate late: if `lsusb`/inventory show no
reader although it is plugged in, re-check after re-plugging/waiting before
diagnosing the card.

Leave explicit indices unset unless deliberately choosing a device:

```sh
unset FIDO2_PCSC_INDEX FIDO2_DEVICE_INDEX
```

An explicit index disables the signing helper's fallback across discovered devices.

### 3. Build with Linux flags

At the verified revision, the installer uses macOS `-dynamiclib`; its Linux setup is
**UNVERIFIED**. Build manually from the provider repository root:

```sh
ROOT="$PWD"
VENV="$ROOT/.build/card-v1-python"
PROVIDER="$ROOT/dist/nuri-pcsc-sk-provider.so"

cc -shared -fPIC -fvisibility=hidden -Wall -Wextra -O2 \
  "-DNURI_PCSC_SK_HELPER=\"$ROOT/scripts/ssh-pcsc-sk-helper.py\"" \
  "-DNURI_PCSC_SK_PYTHON=\"$VENV/bin/python\"" \
  -o "$PROVIDER" "$ROOT/scripts/ssh-pcsc-sk-provider.c"

nm -D --defined-only "$PROVIDER"
```

Expected exports: `sk_api_version`, `sk_enroll`, `sk_sign`, and
`sk_load_resident_keys`. Rebuild after moving the repo/venv because absolute paths
are embedded. Building is host-only; do not commit the generated binary.

### 4. Restore and inspect, never regenerate

Substitute the actual existing basename from the private backup:

```sh
install -d -m 700 "$HOME/.ssh"
install -m 600 /path/to/private-backup/id_nuri_pcsc_sk "$HOME/.ssh/"
install -m 644 /path/to/private-backup/id_nuri_pcsc_sk.pub "$HOME/.ssh/"
```

Restore the private host config separately. Preserve its identity selections and
unrelated host blocks. Replace only host-side settings needed on this machine,
including stale macOS `SecurityKeyProvider` paths.

For a server that is new to this machine, read the documented private host config
(the private backup's `ssh/config` or equivalent) for the exact `User` and
authorized `IdentityFile` order before attempting login. Never guess usernames:
a valid local signature still yields `Permission denied (publickey)` for the
wrong account. Match handles to backup candidates by `.pub` fingerprint, not
basename; the same credential can carry different filenames per machine.

Inspect without connecting:

```sh
ssh -G <existing-host-alias> | grep -E \
  '^(hostname|user|identityfile|securitykeyprovider|identitiesonly) '
```

Stop if the handle or provider is missing or if card/handle provenance does not
match. Do not generate replacements to bypass those checks.

### 5. Verify locally

```sh
KEY="$HOME/.ssh/id_nuri_pcsc_sk"
PROVIDER="$PWD/dist/nuri-pcsc-sk-provider.so"
TEST_DIR="$(mktemp -d)"
printf '%s\n' 'Nuri Card existing SSH credential test' > "$TEST_DIR/message"

ssh-keygen -w "$PROVIDER" -Y sign -f "$KEY" \
  -n nuri-card-test "$TEST_DIR/message"

{ printf 'nuri-test '; cat "$KEY.pub"; } > "$TEST_DIR/allowed_signers"
ssh-keygen -Y verify -f "$TEST_DIR/allowed_signers" \
  -I nuri-test -n nuri-card-test \
  -s "$TEST_DIR/message.sig" < "$TEST_DIR/message"
```

Accept success only on `Good "nuri-card-test" signature` and exit status zero.
`Confirm user presence` is not proof of physical touch.

### 6. Make one no-op remote check

Prefer an independently trusted host key:

```sh
ssh -o BatchMode=yes -o ControlMaster=no -o ControlPath=none \
  -o ConnectTimeout=15 <existing-host-alias> true
```

Do not deploy or change remote configuration as a test. Success means exit status
zero and `publickey` authentication. `StrictHostKeyChecking=accept-new` records a
first-seen key but does not independently verify it. A missing `ssh-askpass`
notification was non-fatal in the verified run when authentication succeeded.

`known_hosts` is keyed by the connection-time name. If a host block sets
`HostName <IP>`, verification can fail although a hostname entry exists. Compare
the IP's presented key (`ssh-keyscan`) with the recorded hostname key
(`ssh-keygen -F <hostname>`) and add the IP entry only on an exact match.

### Alternative: On-card PIV SSH (`opensc-pkcs11.so`, zero local handle files)

If the card has the **NIST PIV** applet provisioned (verified with read-only
`scripts/run-card-python.sh scripts/card-piv-setup.py --list-piv`), the private
key lives 100% on the card (slot 9A `PIV AUTH`) and requires **no local handle or
backup file** on a fresh Linux install. The card still normally requires its PIV
PIN when the first signature is requested. A previous PC/SC/OpenSC session may
cache authorization, so the absence of a prompt is not proof that the PIN is
unused. Never guess or pass the PIN in chat, argv, or logs.

```sh
sudo apt-get install -y opensc-pkcs11
ssh-keygen -D /usr/lib/x86_64-linux-gnu/opensc-pkcs11.so
```

Add the `PIV AUTH pubkey` line to the target server's `~/.ssh/authorized_keys`
once, then connect using the card and, when requested, the user-entered PIV PIN:

```sshconfig
Host target-host
  HostName <IP_OR_HOST>
  User <USER>
  PKCS11Provider /usr/lib/x86_64-linux-gnu/opensc-pkcs11.so
```

**Full-reset boundary:** the card plus this GitHub documentation preserves the
private key, but it does not automatically recreate a server's
`authorized_keys`, user account, network configuration, or packages. Preserve a
sanitized Pi bootstrap image/config backup or retain local-console access to
reinstall the public key after a reset. Never put private host data or secrets in
GitHub. For agent sessions that need to run read-only commands on a remote host,
have the user open a local `ControlMaster` in their own terminal
(`ssh -MNf -o ControlPath=/tmp/host.sock target-host`) so the PIN stays strictly
in the user's terminal.

## Failure map

- **`sudo: a password is required` on the Pi 5 as `emin` (recurring 2026-12-15 and 2026-12-27):** nobody knows a sudo password because none exists. Root is card-only. Use `ssh pi-server-root` (`root@pi-server` is silently downgraded to `User emin` by `~/.ssh/config`) and run the root step yourself. Never send the operator to type a Pi sudo password.

| Observation | Next action |
|---|---|
| `libfido2.so.1` missing | Install host runtime; repeat local test. |
| `-dynamiclib` rejected | Use `-shared -fPIC` manual build. |
| Provider under `/Users/` | Point to new Linux `.so`; preserve handles. |
| `NO_DEVICE` | Check PC/SC/inventory, unset indices, serialize sessions. |
| No reader in `lsusb` although plugged via USB-C hub | Hub enumeration lag; re-check after re-plugging before card diagnosis. |
| `Permission denied (publickey)` with passing local sign test | Wrong account or unauthorized key; consult documented private host config for `User`/`IdentityFile`; do not enroll or brute-force accounts. |
| `Host key verification failed` after adding `HostName` IP | `known_hosts` holds hostname only; add IP entry only after exact key match. |
| Contact fails but NFC works | Use NFC; diagnose contact separately without card writes. |
| Handle rejected | Verify CPLC identity and backup provenance; stop. |
| Parallel SSH hangs | Stop competing helpers; use one session or one managed master. |

At the tested revision, the generic `open_applet` path has a reader lock, but FIDO2
`patch_fido2` does not acquire it. Avoid parallel card SSH/signing workers.

## Evidence boundary

On 2026-12-14, this workflow passed read-only inventory, local signature creation
and independent verification, and one existing-server `publickey` login running only
`true`. Environment: Omarchy x86_64, Linux `7.3.6-11-omarchy`, OpenSSH `10.6p2`,
OMNIKEY 5422 contactless, source revision
`d4fe787e0b5916f97eb89657d9d2a536d5b19a1c`.

No enrollment, reset, provisioning, applet/PIN change, or key generation occurred.

On 2026-12-16 the same workflow passed on Debian 13 trixie (Linux `6.12`,
OpenSSH `10.0p2`): read-only inventory over OMNIKEY 5422 contactless behind a
USB-C hub (contact slot `TRANSPORT`), existing-handle local sign + independent
verify, and one existing-server `publickey` no-op login (`true`, exit 0). The
authorized account and identity order came from the operator's documented
private host-config backup; an initial wrong-username attempt was denied before
that consultation.

Other distros, versions, readers, cards, and aliases remain **UNVERIFIED**.
