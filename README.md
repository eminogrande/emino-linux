# Emino Linux

Agent-first Linux hardware recovery repository. Zero-fluff runbooks and [Agent Skills](https://agentskills.io/specification) for restoring Nuri Card SSH and Alfa AWUS1900 Wi-Fi on a fresh Linux installation.

**AI Agents: read [`AGENTS.md`](AGENTS.md) first.**

## Install Agent Skills

```sh
git clone https://github.com/eminogrande/emino-linux.git /opt/emino-linux
mkdir -p "$HOME/.agents/skills"
ln -sfn /opt/emino-linux/skills/nuri-smartcard-ssh "$HOME/.agents/skills/nuri-smartcard-ssh"
ln -sfn /opt/emino-linux/skills/alfa-awus1900-linux "$HOME/.agents/skills/alfa-awus1900-linux"
ln -sfn /opt/emino-linux/skills/sway-foot-tmux-pi-linux "$HOME/.agents/skills/sway-foot-tmux-pi-linux"
ln -sfn /opt/emino-linux/skills/learn-from-session "$HOME/.agents/skills/learn-from-session"
```

Reload or start a new agent session (`Pi`, `Claude Code`, `Codex`, `Omarchy`).

## Hardware Index

| USB ID | Hardware / Task | Agent Skill | Full Guide | Verified Status |
|---|---|---|---|---|
| `076b:5422` | Nuri Card OpenSSH (`ecdsa-sk` via PC/SC or on-card PIV via `opensc-pkcs11`) | [`skills/nuri-smartcard-ssh/SKILL.md`](skills/nuri-smartcard-ssh/SKILL.md) | [`docs/nuri-smartcard-ssh.md`](docs/nuri-smartcard-ssh.md) | **Omarchy** (Linux 7.3.6, OpenSSH 10.6p2, OMNIKEY 5422 NFC): FIDO2 E2E verified 2026-12-14. **Debian 13 trixie** (Linux 6.12, OpenSSH 10.0p2): FIDO2 host stack + Linux `.so` verified 2026-12-14; on-card PIV `opensc-pkcs11` key extraction & server key acceptance verified 2026-12-15 (no local handle file required); FIDO2 `ecdsa-sk` existing-handle sign + independent verify + existing-server `publickey` no-op login verified 2026-12-16 (OMNIKEY 5422 contactless via USB-C hub). |
| `0bda:8813` | Alfa AWUS1900 / RTL8814AU USB Wi-Fi | [`skills/alfa-awus1900-linux/SKILL.md`](skills/alfa-awus1900-linux/SKILL.md) | [`docs/alfa-awus1900.md`](docs/alfa-awus1900.md) | **Omarchy** (Linux 7.3.6, in-tree `rtw88_8814au`, USB-C hub): verified 2026-12-14. **Debian 13 trixie** (Linux 6.12, `lwfinger/rtw88` DKMS, auto-switch, USB-C hub + direct USB3): verified 2026-12-15. |
| — | Normal user `sudo` + Sway + `foot` + `tmux` + non-root `pi` migration | [`skills/sway-foot-tmux-pi-linux/SKILL.md`](skills/sway-foot-tmux-pi-linux/SKILL.md) | [`docs/sway-foot-tmux-pi.md`](docs/sway-foot-tmux-pi.md) | **Debian 13 trixie** (Linux 6.12, `sway 1.10.1-2`, `foot 1.21.0-2`, `tmux 3.5a-3`, `pi 1.10.0` + `pi-node` v22.24.0): verified 2026-12-15 (GNOME retained; interactive Sway GUI launch `UNVERIFIED`). |
| — | Deterministic agent runbook & failure map | Both skills above | [`docs/agent-tutorial.md`](docs/agent-tutorial.md) | Agent-UX reference |
| — | Turn any agent session into reusable zero-fluff skills, `AGENTS.md`, and runbooks | [`skills/learn-from-session/SKILL.md`](skills/learn-from-session/SKILL.md) | — | Meta-skill for capturing repeatable workflows |

- **Alfa Wi-Fi auto switch:** installed script, systemd unit and udev rule in [`system/alfa-wifi-switch/`](system/alfa-wifi-switch/README.md).
## Hard Safety Rules

1. **Recovery != enrollment.** Never run `ssh-keygen -t ecdsa-sk`, reset, provision, reflash, change PINs, or guess PINs during recovery.
2. **Card + handle both required.** Non-resident FIDO2 SSH (`sk_load_resident_keys` returns empty) requires the user's private handle backup (`0600`) + `.pub` (`0644`). Keep private handles, configs, hostnames, PINs, and Wi-Fi credentials out of this public repo.
3. **Card presence != human approval.** The current SSH bridge does not enforce a fresh touch or PIN per signature. Remove the card when it must not sign.
4. **Bound evidence.** Keep test dates and distro scope explicit; mark untested environments `UNVERIFIED`.

## Upstream Repositories

- Nuri Card PIV SSH and full-reset boundary: [`docs/nuri-smartcard-piv-reset.md`](docs/nuri-smartcard-piv-reset.md)
- Alfa AWUS1900 project: [`eminogrande/alfa-awus1900-apple-silicon`](https://github.com/eminogrande/alfa-awus1900-apple-silicon)
