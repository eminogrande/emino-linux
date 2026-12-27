# Restore existing Nuri Card SSH access on native Linux

Verified on **2026-12-14** (Omarchy) and re-verified end-to-end on **2026-12-16**
(Debian 13 trixie: existing-handle signature, independent verification, and one
existing-server `publickey` no-op login). This is a recovery/migration guide for an SSH credential
that already works on another machine. It does not create or authorize a new key.

## Before you start

You need all of these:

- The same physical Nuri Card used by the existing credential.
- The existing private OpenSSH credential-handle file and matching `.pub` file from
  an authorized private backup.
- A server that already authorizes that existing public key, plus a separately
  trusted way to recover access if the test fails.
- A PC/SC smart-card reader. The verified reader was an HID OMNIKEY 5422.

**The card alone is not enough for the current non-resident FIDO2 path.** The handle
contains wrapped credential material required for signing. It is not an ordinary
software private key, but it must still be preserved with mode `0600` and never
published. If it is missing, stop and locate the backup; do not run enrollment as a
recovery shortcut.

## Verified evidence and limits

| Item | Observation |
|---|---|
| Host | Omarchy x86_64 |
| Kernel | Linux `7.3.6-11-omarchy` |
| OpenSSH | `10.6p2` |
| Source revision tested | `d4fe787e0b5916f97eb89657d9d2a536d5b19a1c` |
| Reader | HID Global OMNIKEY 5422 (`076b:5422`) |
| Working interface | Contactless/NFC, reader name containing `OMNIKEY 5422CL` |
| Protocol selected | `default` |
| Local proof | Existing ECDSA-SK handle signed; independent OpenSSH verification passed |
| Live proof | Existing server accepted `publickey` and ran only `true` |
| Card lifecycle operations | None: no enrollment, reset, provisioning, applet/PIN change, or key generation |
| Debian 13 re-verification (2026-12-16) | Linux `6.12`, OpenSSH `10.0p2`, OMNIKEY 5422 behind a USB-C hub (contactless); existing handle signed, independent verify passed, existing server accepted `publickey` and ran only `true` |

The contact slot was unresponsive in this particular run while NFC worked. This is
not proof that every contact-slot problem has the same cause. Other distros,
OpenSSH versions, cards, readers, and aliases are **UNVERIFIED** until tested.
Signing can advance the authenticator counter even though it creates no credential.

## Pi 5: root without a sudo password

Recurring trap (2026-12-15, 2026-12-27): the Pi 5 user `emin` has no sudo
password and nobody knows one. `sudo` on the Pi always fails. Root on the Pi is
card-only (`PermitRootLogin prohibit-password`, `PasswordAuthentication no`):

```sh
ssh pi-server-root 'tailscale up ...'   # root, card-signed, no password
```

`root@pi-server` does **not** work: the `User emin` line in `~/.ssh/config`
overrides a user given on the command line, so the session lands as `emin`
and the next `sudo` fails. Use the `pi-server-root` alias. If `emin` must run a
root tool later (for example `tailscale`), run `tailscale set --operator=emin`
once as root instead of inventing a password.

The current bridge does **not** guarantee a fresh physical touch or PIN verification
for each signature. OpenSSH may print `Confirm user presence`, but that text is not
proof of a physical action. Remove the card whenever it must not be available for
signing, and avoid concurrent card-signing sessions.

Canonical security details:
[Nuri Card SSH security boundary](https://github.com/nuri-com/nuri-passkey-prf-smartcard/blob/main/docs/ssh-smartcard.md#security-boundary).

## 1. Install host dependencies

Required components:

- C compiler and basic build tools.
- Python 3.10+ with `venv` and `pip`; PC/SC development headers if PySCard must build.
- PC/SC service, CCID driver, and optionally `pcsc-tools` for `pcsc_scan`.
- OpenSSH with `ecdsa-sk` support.
- The `libfido2` runtime.

On the verified Omarchy host:

```sh
omarchy pkg add pcsclite ccid pcsc-tools libfido2
```

Equivalent interactive Arch command:

```sh
sudo pacman -S --needed pcsclite ccid pcsc-tools libfido2
```

On another distro, install its equivalent packages. If PySCard reports missing
PC/SC headers, install the distro's PC/SC development package as well. That package
mapping is unverified here.

Enable PC/SC socket activation where systemd supports it:

```sh
sudo systemctl enable --now pcscd.socket
systemctl status pcscd.socket --no-pager
```

If the distro manages `pcscd.service` instead, use its documented service path. Do
not replace the whole OS or perform a full upgrade just to install these packages.

### Why `libfido2` matters with a custom provider

OpenSSH's own `ssh-sk-helper` is linked against `libfido2.so.1`. Without the runtime,
it exits before loading the Nuri provider:

```text
/usr/lib/ssh/ssh-sk-helper: error while loading shared libraries: libfido2.so.1: cannot open shared object file: No such file or directory
```

Install the host library; do not modify the card.

## 2. Get the provider source and Python environment

```sh
git clone https://github.com/nuri-com/nuri-passkey-prf-smartcard.git
cd nuri-passkey-prf-smartcard
scripts/run-card-python.sh -c 'import fido2, smartcard'
```

The launcher creates `.build/card-v1-python` and installs pinned requirements when
needed. On the verified host, PySCard built successfully with Python 3.14.

## 3. Identify the card read-only

```sh
scripts/run-card-python.sh scripts/card-readers.py --json
```

Confirm the expected CPLC serial from your private records and the `FIDO2` applet
before using any handle. The inventory uses applet SELECT and GET DATA probes; it
does not enroll or sign.

Optional basic reader check:

```sh
timeout 10s pcsc_scan
```

A generic NFC ATR can match many products and is not a unique card identity. Trust
the CPLC serial and applet inventory instead. If contact fails but NFC passes this
inventory, leave the card flat on the NFC pad and continue through that interface.
Do not reset or reflash in response.

Leave explicit FIDO2 indices unset unless deliberately selecting one device:

```sh
unset FIDO2_PCSC_INDEX FIDO2_DEVICE_INDEX
```

During signing, an explicit index disables the helper's fallback across discovered
devices.

## 4. Build the provider for Linux

At the tested revision, `scripts/install-ssh-card-host.sh` uses macOS `-dynamiclib`
and its Linux installation is **UNVERIFIED**. Build the same provider source with
Linux shared-library flags from the repository root:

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

Expected exports:

```text
sk_api_version
sk_enroll
sk_sign
sk_load_resident_keys
```

Building is host-only and does not contact the card. The provider embeds absolute
helper/Python paths, so rebuild after moving the repo or virtual environment. Do not
copy a provider binary built on the old installation into a different setup and
assume its embedded paths still work.

## 5. Restore the existing handle and configure SSH

This example uses the generic basename `id_nuri_pcsc_sk`. Substitute the actual
existing basename from your private backup without changing its contents:

```sh
install -d -m 700 "$HOME/.ssh"
install -m 600 /path/to/private-backup/id_nuri_pcsc_sk "$HOME/.ssh/"
install -m 644 /path/to/private-backup/id_nuri_pcsc_sk.pub "$HOME/.ssh/"
```

Do **not** run `ssh-keygen -t ecdsa-sk` to replace a missing handle during migration.

Before creating a host block for a server that is new to this machine, consult the
operator's documented private host-config backup (the private backup's `ssh/config`
or equivalent). It records the exact `User`, authorized `IdentityFile` order, and
fallback keys per host. Do not guess usernames: a locally valid signature still
fails with `Permission denied (publickey)` when the account is wrong or the key is
not authorized there. Match restored handles to backup candidates by `.pub`
fingerprint, never by basename — the same credential may be stored under different
filenames on different machines.

Restore your private host configuration separately, or create a host block using
the existing identity. Example with placeholders:

```sshconfig
Host nuri-card-host
  HostName server.example.com
  User YOUR_SERVER_USER
  IdentityFile /home/YOUR_LINUX_USER/.ssh/id_nuri_pcsc_sk
  SecurityKeyProvider /absolute/path/to/nuri-passkey-prf-smartcard/dist/nuri-pcsc-sk-provider.so
  IdentitiesOnly yes
  ConnectTimeout 15
```

Preserve unrelated host blocks and existing identity selections. Replace stale
macOS provider paths under `/Users/...` with the newly built Linux provider path.
Check the effective configuration without connecting:

```sh
ssh -G nuri-card-host | grep -E \
  '^(hostname|user|identityfile|securitykeyprovider|identitiesonly) '
```

Confirm that the identity file and provider both exist before signing.

## 6. Test locally before logging into a server

Set `KEY` to the restored handle. This creates no credential and no remote session,
but it requests one signature and can advance the authenticator counter:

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

Success ends with `Good "nuri-card-test" signature` and exit status zero. If this
fails, troubleshoot the host/provider/reader path; do not enroll a new credential.

## 7. Make one non-destructive SSH check

Prefer an independently trusted server host key. Use one serialized session and a
no-op remote command:

```sh
ssh -o BatchMode=yes -o ControlMaster=no -o ControlPath=none \
  -o ConnectTimeout=15 nuri-card-host true
```

Success means exit status zero and authentication with `publickey`. Do not deploy or
change remote configuration as a connectivity test.

If `StrictHostKeyChecking=accept-new` is needed on a new machine, understand that it
only records a first-seen host key; it does not independently verify that key. Use
an existing trust source when available. A missing `ssh-askpass` notification was
non-fatal in the verified run when public-key authentication otherwise succeeded.

`known_hosts` entries are keyed by the name used at connection time. If a later
host block sets `HostName <IP>`, verification can fail even though the hostname
entry exists. Before adding an IP entry, confirm the IP presents the **same** host
key already recorded for the hostname (`ssh-keyscan -t ed25519 <IP>` vs
`ssh-keygen -F <hostname>`); add the IP entry only on an exact match.

## Failure map

| Observation | Correct next action |
|---|---|
| `libfido2.so.1: cannot open shared object file` | Install the host `libfido2` runtime and rerun the local test. |
| Linux compiler rejects `-dynamiclib` | Use the manual `-shared -fPIC` build above. |
| Provider path starts with `/Users/` | Point `SecurityKeyProvider` to the new Linux `.so`; keep handles unchanged. |
| `NO_DEVICE` / `device not found` | Check PC/SC, run read-only inventory, unset FIDO2 indices, and stop competing sessions. |
| No reader in `lsusb` although plugged into a USB-C hub | Hub enumeration can lag; re-check `lsusb`/`pcsc_scan` after re-plugging before diagnosing the card. |
| `Permission denied (publickey)` although the local signature test passes | Wrong account or unauthorized key: consult the documented private host config for the exact `User`/`IdentityFile`; do not enroll or guess further accounts. |
| `Host key verification failed` after adding a `HostName` IP block | `known_hosts` may hold only the hostname; compare the IP's key to the recorded hostname key and add the IP entry only on exact match. |
| Contact slot unresponsive but NFC works | Use the working NFC interface; diagnose contact separately without modifying the card. |
| Handle rejected | Verify card identity and handle provenance; stop rather than generate a replacement. |
| SSH hangs with parallel workers | Serialize sessions; after success, optionally reuse one managed `ControlMaster`. |
| `Confirm user presence` with no physical prompt | Expected under this bridge; not fresh-touch or PIN proof. |

At the tested revision, the generic `open_applet` path has a per-reader process lock,
but the FIDO2 `patch_fido2` connection path does not acquire it. Until that changes,
do not run parallel card SSH/signing helpers.

Agent runbook: [`skills/nuri-smartcard-ssh/SKILL.md`](../skills/nuri-smartcard-ssh/SKILL.md).
