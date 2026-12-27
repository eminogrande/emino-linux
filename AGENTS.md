# AGENTS.md — Emino Linux

Machine-first hardware recovery contract for AI coding agents on native Linux.
Follow this file directly. Do not ask the user questions that can be answered by inspecting the host.

## 1. Hardware Router

Run `lsusb` first and route by USB ID:

| USB ID / Task | Device / Workflow | Skill | Guide |
|---|---|---|---|
| `076b:5422` | HID OMNIKEY 5422 smartcard reader (Nuri Card SSH) | `skills/nuri-smartcard-ssh/SKILL.md` | `docs/nuri-smartcard-ssh.md` |
| `0bda:8813` | Realtek RTL8814AU / Alfa AWUS1900 Wi-Fi | `skills/alfa-awus1900-linux/SKILL.md` | `docs/alfa-awus1900.md` |
| Desktop workflow | Normal user `sudo` + Sway + foot + tmux + non-root `pi` | `skills/sway-foot-tmux-pi-linux/SKILL.md` | `docs/sway-foot-tmux-pi.md` |
| `pi-server` | Raspberry Pi 5. User `emin` has **no sudo password**; root is card-only via `ssh pi-server-root` | `skills/nuri-smartcard-ssh/SKILL.md` | `docs/nuri-smartcard-ssh.md` |

Full end-to-end agent runbook: `docs/agent-tutorial.md`.

## 2. Hard Invariants (NEVER VIOLATE)

1. **Card recovery is NOT enrollment.** NEVER run `ssh-keygen -t ecdsa-sk`, reset, provision, reflash, install/delete applets, generate/import keys, change PINs, or guess PINs.
2. **Choose the SSH applet deliberately:** the custom FIDO2 `ecdsa-sk` provider is the PIN-less/UV-less SSH path used by the existing paymentrequired.com-style access; it requests UP but the bridge synthesizes the assertion flag and discards OpenSSH's PIN argument. The PIV `opensc-pkcs11` path is a separate key and may request PIV authorization. Never infer one path from the other.
3. **Non-resident FIDO2 SSH requires BOTH card + existing handle file.** `sk_load_resident_keys` returns an empty list. If no existing handle (`~/.ssh/<handle>` + `.pub`) exists on disk, complete host setup + provider build + read-only inventory, then **STOP** and report the single missing prerequisite (the user's handle backup).
4. **Read-only card check first.** Always run `scripts/card-readers.py --json` before any signing operation. A generic NFC ATR is not unique identity; check CPLC serial + `FIDO2` applet presence.
5. **Dual-interface readers (OMNIKEY 5422):** If contact slot reports `TRANSPORT` / unresponsive while NFC (`OMNIKEY 5422CL`) returns `"card": true` with `"FIDO2"`, use NFC. Do not modify the card.
6. **Unset FIDO2 device indices** (`unset FIDO2_PCSC_INDEX FIDO2_DEVICE_INDEX`) unless targeting a specific reader; setting them disables fallback.
7. **Serialize card operations.** `patch_fido2` does not acquire the reader lock; never run parallel card SSH/signing processes.
8. **Security boundary:** FIDO2 SSH through this bridge does not enforce fresh physical touch, PIN, or fingerprint. `Confirm user presence` is not proof of physical action. PIV authorization is a separate applet path.
9. **No secrets in git or logs:** Never commit or print private hostnames/IPs, private card serials, credential handles, private keys, PINs, Wi-Fi passwords, or server transcripts.
10. **No unsolicited full OS upgrades.** Install only required packages.
11. **Bound evidence:** State exact OS/kernel/OpenSSH tested and label untested steps `UNVERIFIED`.

## 3. Nuri Card SSH — Deterministic Execution Sequence

0. **Recurring trap (2026-12-15, 2026-12-27): no sudo password exists on the Pi 5.** Agents keep hitting `sudo: a password is required` as `emin` and then send the operator to type a password they do not have. Root on the Pi is card-only: run `ssh pi-server-root` (alias in `~/.ssh/config`; `root@pi-server` does NOT work because the `User emin` line wins) and do the root step yourself. If the operator must never be asked for a Pi sudo password, that is the rule. Record a new recurring trap in `~/.ssh/config` and this file, not only in hub memory.

1. **Detect OS:** `cat /etc/os-release && ssh -V && ldd /usr/lib/openssh/ssh-sk-helper 2>/dev/null || ldd /usr/lib/ssh/ssh-sk-helper`
2. **Install host deps + enable PC/SC:**
   - **Arch/Omarchy:** `omarchy pkg add pcsclite ccid pcsc-tools libfido2` (or `pacman -S --needed ...`)
   - **Debian/Ubuntu:** `apt-get update && DEBIAN_FRONTEND=noninteractive apt-get install -y pcscd libccid pcsc-tools libpcsclite-dev libfido2-1 python3-venv python3-pip python3-dev swig build-essential`
   - **Service:** `systemctl enable --now pcscd.socket`
3. **Fetch provider source (sparse, fast on slow links):**
   ```sh
   git -c http.version=HTTP/1.1 clone --depth 1 --filter=blob:none --no-checkout \
     https://github.com/nuri-com/nuri-passkey-prf-smartcard.git /opt/nuri-passkey-prf-smartcard
   cd /opt/nuri-passkey-prf-smartcard
   git sparse-checkout set --no-cone '/scripts/**' '/requirements*' '/docs/ssh-smartcard.md' '/docs/ssh-linux.md' '/skills/**'
   git checkout
   ```
4. **Build Python venv:**
   - Default: `scripts/run-card-python.sh -c 'import fido2, smartcard; print("OK")'`
   - Debian slow-link fallback (avoids downloading `swig` wheel inside pip build isolation):
     ```sh
     python3 -m venv .build/card-v1-python
     .build/card-v1-python/bin/pip install --no-index --find-links /usr/share/python-wheels setuptools
     .build/card-v1-python/bin/pip install --no-build-isolation --resume-retries 10 --timeout 120 \
       --disable-pip-version-check -r requirements-card-v1.txt
     sha256sum requirements-card-v1.txt | awk '{print $1}' > .build/card-v1-python/.nuri-card-requirements-sha256
     ```
5. **Read-only card inventory:**
   ```sh
   unset FIDO2_PCSC_INDEX FIDO2_DEVICE_INDEX
   scripts/run-card-python.sh scripts/card-readers.py --json
   ```
   Require: `"card": true` and `"FIDO2"` in `"applets"`.
6. **Build Linux SK provider (`scripts/install-ssh-card-host.sh` is macOS `-dynamiclib`, do NOT use on Linux):**
   ```sh
   mkdir -p dist
   ROOT="$PWD"
   cc -shared -fPIC -fvisibility=hidden -Wall -Wextra -O2 \
     "-DNURI_PCSC_SK_HELPER=\"$ROOT/scripts/ssh-pcsc-sk-helper.py\"" \
     "-DNURI_PCSC_SK_PYTHON=\"$ROOT/.build/card-v1-python/bin/python\"" \
     -o "$ROOT/dist/nuri-pcsc-sk-provider.so" "$ROOT/scripts/ssh-pcsc-sk-provider.c"
   nm -D --defined-only "$ROOT/dist/nuri-pcsc-sk-provider.so"
   ```
   Require all 4 exports: `sk_api_version`, `sk_enroll`, `sk_sign`, `sk_load_resident_keys`.
7. **Locate existing SSH handle (or use on-card PIV):** Check `~/.ssh/` (and `/home/*/.ssh/` if root).
   - **If FIDO2 handle is missing AND `"PIV"` is in `"applets"`:** Check read-only `scripts/run-card-python.sh scripts/card-piv-setup.py --list-piv`. If provisioned, install `opensc-pkcs11` and read the on-card public key with `ssh-keygen -D /usr/lib/x86_64-linux-gnu/opensc-pkcs11.so` (zero local handle files required; uses `PKCS11Provider /usr/lib/x86_64-linux-gnu/opensc-pkcs11.so` + user-entered PIV PIN — never guess PIN). If the server only authorized the FIDO2 handle, **STOP** and offer either restoring the handle or authorizing the PIV public key once on the server.
   - **If FIDO2 handle is missing and no PIV:** STOP. Report completed steps + provider path + exact requirement (existing handle `0600` + `.pub` `0644`).
   - **If present:** Configure `SecurityKeyProvider /opt/nuri-passkey-prf-smartcard/dist/nuri-pcsc-sk-provider.so` and `IdentitiesOnly yes`, run local `ssh-keygen -w "$PROVIDER" -Y sign` + `-Y verify` (require `Good "nuri-card-test" signature`), then run one serialized no-op check:
     `ssh -o BatchMode=yes -o ControlMaster=no -o ControlPath=none -o ConnectTimeout=15 <alias> true`

## 4. Alfa AWUS1900 — Quick Rules

- Inspect `lsusb` (`0bda:8813`) and `ip link` / `nmcli device status` first; USB port moves rename interfaces.
- Prefer in-tree `rtw88_8814au` (Linux 6.16+). On older kernels (e.g. Debian 13 Linux 6.12), install `lwfinger/rtw88` via DKMS + `make install_fw` + `rtw88.conf` (not legacy `morrownr/8814au`).
- Optional automatic Alfa ↔ built-in Wi-Fi handoff: `/usr/local/sbin/alfa-wifi-switch` + systemd + udev (`0bda:8813`), exiting early when `speedbond-bin` is active.
- USB-C hub `cdc_ether` Ethernet (`enx...`): if NetworkManager loops failed DHCP popups with no cable, set `connection.autoconnect no` (keeps LAN usable on demand). If a Raspberry Pi is directly attached via cable, set `ipv4.method shared` to serve DHCP + NAT.
- Never pass Wi-Fi passwords in argv, logs, or chat; use `nmcli --ask`.

## 5. Sway + foot + tmux + Non-Root `pi` — Quick Rules

- Do **NOT** remove GNOME unless explicitly requested.
- Grant `sudo` (`usermod -aG sudo <user>`), install `sway foot tmux`, copy `/etc/sway/config` to `/home/<user>/.config/sway/config`, set `set $term foot tmux new -A -s main`, and `chown -R <user>:<user> /home/<user>/.config/sway`.
- When `pi` was initially installed as `root`, `/usr/local/bin/pi` symlinks into `0700 /root/.pi/agent/bin/pi` and bundled Node lives only in `/root/.local/share/pi-node/`.
- **NEVER `chmod 755 /root`.** Instead copy `bin/`, `install/`, bundled `pi-node`, and non-session config (`auth.json`, `models-store.json`, `settings.json`) into `/home/<user>/`, update `/home/<user>/.pi/agent/install/managed-install.json` `entrypoint.path`, set `chown -R <user>:<user>` and `chmod 600` on `auth.json` + `models-store.json`.
- **CRITICAL:** `rm -f /usr/local/bin/pi` BEFORE writing the multi-user wrapper script (`exec "$HOME/.pi/agent/bin/pi" "$@"`), otherwise writing through the symlink overwrites `/root/.pi/agent/bin/pi`.
- Verify both `su - <user> -c 'which pi && pi --version'` and root `pi --version`. Full runbook: `skills/sway-foot-tmux-pi-linux/SKILL.md`.
