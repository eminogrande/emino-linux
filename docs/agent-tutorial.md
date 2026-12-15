# Agent Tutorial: Using Emino Linux with an AI Coding Agent

This tutorial explains how to point an AI coding agent (Pi, Claude Code, Codex,
Omarchy agents, or any [Agent Skills](https://agentskills.io/specification)-compatible
harness) at this repository after a fresh Linux install so it can safely restore your
hardware without damaging your smartcard or leaking secrets.

## 1. Install the skills for your agent

Clone this repository and link its skills into `~/.agents/skills/`:

```sh
git clone https://github.com/eminogrande/emino-linux.git /opt/emino-linux
mkdir -p "$HOME/.agents/skills"
ln -sfn /opt/emino-linux/skills/nuri-smartcard-ssh "$HOME/.agents/skills/nuri-smartcard-ssh"
ln -sfn /opt/emino-linux/skills/alfa-awus1900-linux "$HOME/.agents/skills/alfa-awus1900-linux"
```

Start a new agent session (or run `/reload` in Pi) so the agent discovers the skills.
In Pi, you can also invoke the skill explicitly with `/skill:nuri-smartcard-ssh`.

## 2. What the agent can do vs. what you must provide

| Step | Who does it | Notes |
|---|---|---|
| Install PC/SC, CCID, `libfido2`, build tools | Agent | Uses `omarchy pkg add` / `pacman` on Arch/Omarchy or `apt-get` on Debian/Ubuntu |
| Enable `pcscd.socket` & verify reader | Agent | Read-only `pcsc_scan` |
| Clone `nuri-passkey-prf-smartcard` & set up venv | Agent | Can use sparse clone + `--no-build-isolation` on slow links |
| Run read-only card inventory | Agent | `scripts/card-readers.py --json` (no writes, no PINs) |
| Build Linux `nuri-pcsc-sk-provider.so` | Agent | Manual `cc -shared -fPIC` build; host-only |
| **Restore existing SSH credential handle** | **You** | Copy your private backup (`id_nuri_pcsc_sk` + `.pub`, mode `0600`/`0644`) onto the machine |
| Configure `~/.ssh/config` & verify locally | Agent | Runs `ssh-keygen -Y sign` and `-Y verify` using the restored handle |
| Run one non-destructive SSH check | Agent | Runs `ssh -o BatchMode=yes ... <alias> true` |
| Authenticate `gh` CLI (`gh auth login`) | **You** | Interactive browser/device-code flow; never paste tokens into public repos |

**Important:** The physical Nuri Card alone is not enough for the current non-resident
FIDO2 SSH path (`sk_load_resident_keys` returns an empty list). If the agent stops and
asks for your existing credential-handle backup, **that is the expected safe behavior** —
do not instruct it to run `ssh-keygen -t ecdsa-sk` as a recovery shortcut.

## 3. Prompt templates

### Restore Nuri Card SSH on a fresh Linux machine

```text
Use the nuri-smartcard-ssh skill and read docs/nuri-smartcard-ssh.md.
Set up the PC/SC stack, identify my connected Nuri Card read-only, build the
Linux OpenSSH SK provider, and wait for me to place my existing SSH credential
handle in ~/.ssh before running local and remote verification. Do not enroll,
reset, or modify the card.
```

### Finish SSH verification after restoring your handle

```text
I placed my existing handle at ~/.ssh/id_nuri_pcsc_sk (mode 600) and .pub (mode 644).
Configure an SSH host block pointing to the built nuri-pcsc-sk-provider.so, run the
local ssh-keygen -Y sign/verify test, and verify login with one no-op `true` command.
```

## 4. Distro-specific quick reference

### Arch / Omarchy (verified 2026-12-14 end-to-end)

```sh
omarchy pkg add pcsclite ccid pcsc-tools libfido2
sudo systemctl enable --now pcscd.socket
```

### Debian 13 (trixie) (host stack, inventory, and provider build verified 2026-12-14; handle sign/SSH unverified until handle restored)

```sh
sudo apt-get update
sudo apt-get install -y pcscd libccid pcsc-tools libpcsclite-dev \
  libfido2-1 python3-venv python3-pip python3-dev swig build-essential
sudo systemctl enable --now pcscd.socket
```

If `pyscard` times out downloading a `swig` wheel inside pip's isolated build
environment on a slow link, install `setuptools` into the venv from Debian's local
wheels and build with `--no-build-isolation` using system `swig`:

```sh
.build/card-v1-python/bin/pip install --no-index --find-links /usr/share/python-wheels setuptools
.build/card-v1-python/bin/pip install --no-build-isolation --resume-retries 10 \
  --timeout 120 --disable-pip-version-check -r requirements-card-v1.txt
sha256sum requirements-card-v1.txt | awk '{print $1}' > .build/card-v1-python/.nuri-card-requirements-sha256
```

## 5. Safety checklist for agents

Before finishing any session that touches this repo or the card, confirm:

1. **No card writes:** No enrollment, reset, provisioning, reflashing, applet install/delete, or PIN change occurred.
2. **No secrets in git:** No private hostnames, IP addresses, private card serials, credential handles, private keys, PINs, or server transcripts were added to tracked files.
3. **Bounded claims:** Distinguish what was actually executed and verified on this host/distro from what remains **UNVERIFIED**.
4. **Card removal reminder:** Remind the user that card presence is not fresh touch/PIN approval under the current SSH bridge; remove the card when it must not sign.
