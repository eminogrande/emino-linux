# Agent instructions

Read the guide and skill for the specific device before changing the host.

## Nuri Card SSH

- Use `docs/nuri-smartcard-ssh.md` and `skills/nuri-smartcard-ssh/SKILL.md`.
- Recovery uses the existing card and authorized private credential-handle backup.
  Never enroll, reset, provision, reflash, generate/import keys, change PINs, or
  guess PINs during diagnosis.
- Start with read-only identification. Build the host provider manually on Linux;
  do not confuse host build problems with card failure.
- Test an existing handle locally, then use one no-op SSH command. No deployments or
  remote configuration changes as a connectivity test.
- Do not claim that OpenSSH's user-presence message proves fresh touch or PIN/UV.

## Alfa AWUS1900

- Use `docs/alfa-awus1900.md` and `skills/alfa-awus1900-linux/SKILL.md`.
- Identify the current USB device and interface name first; USB paths can rename the
  interface after moving ports.
- Check the in-tree `rtw88_8814au` driver before installing DKMS or other drivers.
- Never request or print a Wi-Fi password in chat, argv, shell history, or logs. Use
  `nmcli --ask` for a new network after reinstalling.
- Verify association, IP configuration, and interface-bound connectivity. Do not
  claim fallback, 5 GHz operation, injection, or throughput that was not tested.

## Public repository hygiene

- Do not add private hostnames/IPs, card serials from private records, credential
  handles, private keys, PINs, Wi-Fi names/passwords, or personal server transcripts.
- Preserve dates and unverified limits when copying evidence.
- Do not perform a full OS upgrade as a side effect of hardware setup. On Omarchy,
  full upgrades belong to `omarchy update`; elsewhere use the distro's own process.
