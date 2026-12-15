# Emino Linux

Public, sanitized Linux recovery notes and agent skills for hardware that has been
set up and tested on a real machine. Use this repository after a fresh OS install;
no local chat history or checkout from the old installation is required.

## Before wiping the old installation

**Back up your private SSH credential-handle files and private SSH configuration to
an authorized secure location.** They are intentionally not in this public repo.
The Nuri Card and its existing handle are both needed for the current non-resident
FIDO2 SSH path. Do not generate a replacement credential merely because the handle
is missing.

Likewise, no Wi-Fi password or NetworkManager profile is stored here. After a clean
install, connect with `nmcli --ask` and enter the password interactively.

## Start here

```sh
git clone https://github.com/eminogrande/emino-linux.git
cd emino-linux
```

| Hardware/task | Guide | Agent skill | Verified on 2026-12-14 |
|---|---|---|---|
| Restore existing Nuri Card SSH access | [Nuri Card SSH on native Linux](docs/nuri-smartcard-ssh.md) | [nuri-smartcard-ssh](skills/nuri-smartcard-ssh/SKILL.md) | Omarchy x86_64, Linux 7.3.6, OpenSSH 10.6p2, OMNIKEY 5422 NFC; Debian 13 host stack/inventory/provider build |
| Use an Alfa AWUS1900 Wi-Fi adapter | [Alfa AWUS1900 on native Linux](docs/alfa-awus1900.md) | [alfa-awus1900-linux](skills/alfa-awus1900-linux/SKILL.md) | Omarchy x86_64, Linux 7.3.6, in-tree `rtw88_8814au`, USB-C hub |
| Agent onboarding & prompt templates | [Agent Tutorial](docs/agent-tutorial.md) | Both skills above | Pi / Agent Skills (`~/.agents/skills/`) |

For an agent, give it the relevant guide and skill paths. Example:

```text
Read docs/nuri-smartcard-ssh.md and skills/nuri-smartcard-ssh/SKILL.md.
Restore my existing card SSH credential without enrolling or changing the card.
```

## Optional: install the skills for Omarchy agents

From this repository's root:

```sh
mkdir -p "$HOME/.agents/skills"
ln -s "$PWD/skills/nuri-smartcard-ssh" "$HOME/.agents/skills/"
ln -s "$PWD/skills/alfa-awus1900-linux" "$HOME/.agents/skills/"
```

Start a new agent session after linking. Other agent harnesses can read the same
`SKILL.md` files directly or use their own skill-installation directory.

## Safety rules

1. **Card recovery is not enrollment.** Do not reset, provision, reflash, generate
   keys, change PINs, or guess PINs to solve host-side SSH problems.
2. **Preserve secrets.** Never commit SSH handles, private configs, PINs, Wi-Fi
   passwords, NetworkManager exports, or private server transcripts here.
3. **Identify before changing.** Distinguish the OMNIKEY smart-card reader
   (`076b:5422`) from the Alfa Wi-Fi adapter (`0bda:8813`). Check existing kernel
   drivers before installing replacements.
4. **Bound the evidence.** The recorded results prove the listed host, kernel,
   reader, and adapter path only. Adapt package/service commands on another distro
   and label its behavior unverified until tested.
5. **Card presence is not approval.** The current Nuri SSH bridge does not guarantee
   a fresh physical touch or PIN for each signature. Remove the card when it must
   not sign.

## Canonical source repositories

This is a self-contained recovery snapshot, not a replacement for the hardware
projects:

- [Nuri Card source and canonical SSH documentation](https://github.com/nuri-com/nuri-passkey-prf-smartcard)
  — the Linux recovery guide was merged in
  [PR #83](https://github.com/nuri-com/nuri-passkey-prf-smartcard/pull/83).
- [Alfa AWUS1900 project](https://github.com/eminogrande/alfa-awus1900-apple-silicon)
  — includes the macOS VM approach and the native Omarchy/Linux field notes.

When updating this hub, retain test dates and limitations. A copied command is not
new hardware evidence.
