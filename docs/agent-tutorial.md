# Agent Runbook: Nuri Card SSH on Native Linux

Deterministic, zero-fluff execution guide for AI coding agents. Execute top-to-bottom without asking the user questions until a hard prerequisite (missing private handle backup) is hit.

## 0. Invariants

- **DO NOT** enroll, reset, provision, reflash, install/delete applets, generate keys, change PINs, or guess PINs.
- **DO NOT** run `scripts/install-ssh-card-host.sh` on Linux (it uses macOS `-dynamiclib`).
- **DO NOT** run parallel FIDO2/SSH signing processes against the reader (`patch_fido2` has no reader lock).
- **DO NOT** commit or log private hostnames, private card serials, handles, keys, PINs, or server transcripts.

## 1. Install Skills (for future sessions)

```sh
git clone https://github.com/eminogrande/emino-linux.git /opt/emino-linux
mkdir -p "$HOME/.agents/skills"
ln -sfn /opt/emino-linux/skills/nuri-smartcard-ssh "$HOME/.agents/skills/nuri-smartcard-ssh"
ln -sfn /opt/emino-linux/skills/alfa-awus1900-linux "$HOME/.agents/skills/alfa-awus1900-linux"
```

## 2. Inspect Host

```sh
cat /etc/os-release
uname -a
ssh -V
lsusb | grep -E '076b:5422|0bda:8813'
ldd /usr/lib/openssh/ssh-sk-helper 2>/dev/null || ldd /usr/lib/ssh/ssh-sk-helper
```

## 3. Install PC/SC + Build Dependencies

**Arch / Omarchy (E2E verified 2026-12-14):**
```sh
omarchy pkg add pcsclite ccid pcsc-tools libfido2
sudo systemctl enable --now pcscd.socket
```

**Debian 13 (trixie) / Ubuntu (host stack, inventory, provider build verified 2026-12-14):**
```sh
sudo apt-get update
sudo DEBIAN_FRONTEND=noninteractive apt-get install -y \
  pcscd libccid pcsc-tools libpcsclite-dev libfido2-1 \
  python3-venv python3-pip python3-dev swig build-essential
sudo systemctl enable --now pcscd.socket
```

Verify reader visibility (read-only):
```sh
timeout 5s pcsc_scan -n || true
```

## 4. Clone Provider Repo & Build Pinned Python Venv

Use sparse checkout to stay fast on slow/flaky links:
```sh
git -c http.version=HTTP/1.1 clone --depth 1 --filter=blob:none --no-checkout \
  https://github.com/nuri-com/nuri-passkey-prf-smartcard.git /opt/nuri-passkey-prf-smartcard
cd /opt/nuri-passkey-prf-smartcard
git sparse-checkout set --no-cone \
  '/scripts/**' '/requirements*' '/docs/ssh-smartcard.md' '/docs/ssh-linux.md' '/skills/**'
git checkout
```

Build venv:
```sh
scripts/run-card-python.sh -c 'import fido2, smartcard; print("OK")'
```

**Debian slow-link fallback** (if pip stalls downloading a `swig` wheel inside build isolation):
```sh
python3 -m venv .build/card-v1-python
.build/card-v1-python/bin/pip install --no-index --find-links /usr/share/python-wheels setuptools
.build/card-v1-python/bin/pip install --no-build-isolation --resume-retries 10 --timeout 120 \
  --disable-pip-version-check -r requirements-card-v1.txt
sha256sum requirements-card-v1.txt | awk '{print $1}' > .build/card-v1-python/.nuri-card-requirements-sha256
scripts/run-card-python.sh -c 'import fido2, smartcard; print("OK")'
```

## 5. Read-Only Card Inventory

```sh
unset FIDO2_PCSC_INDEX FIDO2_DEVICE_INDEX
scripts/run-card-python.sh scripts/card-readers.py --json
```

**Pass condition:** At least one reader reports `"card": true` and `"FIDO2"` in `"applets"`.
If OMNIKEY 5422 contact slot reports `"error": "TRANSPORT"` while `OMNIKEY 5422CL` (NFC) passes, continue using NFC.

## 6. Build Linux OpenSSH SK Provider

```sh
mkdir -p dist
ROOT="$PWD"
PROVIDER="$ROOT/dist/nuri-pcsc-sk-provider.so"

cc -shared -fPIC -fvisibility=hidden -Wall -Wextra -O2 \
  "-DNURI_PCSC_SK_HELPER=\"$ROOT/scripts/ssh-pcsc-sk-helper.py\"" \
  "-DNURI_PCSC_SK_PYTHON=\"$ROOT/.build/card-v1-python/bin/python\"" \
  -o "$PROVIDER" "$ROOT/scripts/ssh-pcsc-sk-provider.c"

nm -D --defined-only "$PROVIDER"
```

**Pass condition:** Exports `sk_api_version`, `sk_enroll`, `sk_sign`, `sk_load_resident_keys`.
Absolute helper/Python paths are compiled in — rebuild if `/opt/nuri-passkey-prf-smartcard` moves.

## 7. Check for Existing SSH Handle (STOP Gate)

Check `~/.ssh/` (and `/home/*/.ssh/` if running as root) for the existing private handle (`0600`) and `.pub` (`0644`).

- **If missing:** **STOP.** Report completed steps (1–6), provider path (`/opt/nuri-passkey-prf-smartcard/dist/nuri-pcsc-sk-provider.so`), and request the user to restore their existing handle backup + target host/user. Do NOT enroll a replacement key.
- **If present:** Proceed to steps 8–9.

## 8. Configure SSH & Verify Locally

Ensure host block in `~/.ssh/config` sets:
```sshconfig
Host <alias>
  HostName <host>
  User <user>
  IdentityFile <path-to-existing-handle>
  SecurityKeyProvider /opt/nuri-passkey-prf-smartcard/dist/nuri-pcsc-sk-provider.so
  IdentitiesOnly yes
  ConnectTimeout 15
```

Local signature proof (no remote connection; may increment authenticator counter):
```sh
KEY="$HOME/.ssh/<handle>"
PROVIDER="/opt/nuri-passkey-prf-smartcard/dist/nuri-pcsc-sk-provider.so"
TEST_DIR="$(mktemp -d)"
printf '%s\n' 'Nuri Card existing SSH credential test' > "$TEST_DIR/message"
ssh-keygen -w "$PROVIDER" -Y sign -f "$KEY" -n nuri-card-test "$TEST_DIR/message"
{ printf 'nuri-test '; cat "$KEY.pub"; } > "$TEST_DIR/allowed_signers"
ssh-keygen -Y verify -f "$TEST_DIR/allowed_signers" -I nuri-test -n nuri-card-test \
  -s "$TEST_DIR/message.sig" < "$TEST_DIR/message"
```

**Pass condition:** Output contains `Good "nuri-card-test" signature` and exit code `0`.

## 9. Non-Destructive Remote SSH Proof

```sh
ssh -o BatchMode=yes -o ControlMaster=no -o ControlPath=none \
  -o ConnectTimeout=15 <alias> true
```

**Pass condition:** Exit code `0` using `publickey`.

## 10. Failure Map

| Symptom | Fix |
|---|---|
| `libfido2.so.1: cannot open shared object file` | Install `libfido2` (Arch) / `libfido2-1` (Debian). |
| `-dynamiclib` compiler error | Use manual `cc -shared -fPIC` command in Step 6. |
| `SecurityKeyProvider` under `/Users/...` | Replace with `/opt/nuri-passkey-prf-smartcard/dist/nuri-pcsc-sk-provider.so`. |
| `pyscard` pip timeout on slow link | Use Debian `--no-build-isolation` + system `swig` fallback in Step 4. |
| `NO_DEVICE` | Verify `pcscd.socket`, run Step 5 inventory, `unset FIDO2_PCSC_INDEX FIDO2_DEVICE_INDEX`, stop parallel SSH workers. |
| Contact slot unresponsive, NFC works | Keep card on NFC pad; do not touch card state. |
| Handle missing or rejected | STOP; verify backup provenance. Never run `ssh-keygen -t ecdsa-sk`. |
