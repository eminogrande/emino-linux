# Changelog

## 2026-12-27

- Pi 5 root access documented in the always-loaded `AGENTS.md` and the card SSH
  guide: user `emin` has no sudo password, root is card-only through the
  `pi-server-root` ssh alias (`root@pi-server` is overridden by `User emin`).
  This trap recurred after a 2026-12-15 hub memory entry, so it now lives in the
  files every session loads.
## 2026-12-19

- Backed up the installed Alfa Wi-Fi auto switch (`/usr/local/sbin/alfa-wifi-switch`,
  its systemd unit and udev rule) under `system/alfa-wifi-switch/` with install notes.
  The files were installed locally and had no copy in this repo before.

## 2026-12-16

- Nuri Card SSH: Debian 13 trixie FIDO2 `ecdsa-sk` path now verified end-to-end
  (existing-handle local sign + independent OpenSSH verify + one existing-server
  `publickey` no-op login, OpenSSH 10.0p2, OMNIKEY 5422 contactless behind a
  USB-C hub). Previously Debian FIDO2 handle sign/remote SSH were `UNVERIFIED`.
- Guide + skill: new recovery rules — consult the documented private host-config
  backup for exact `User`/`IdentityFile` before attempting a new host (never guess
  usernames); match restored handles by `.pub` fingerprint, not basename.
- Guide + skill: `known_hosts` hostname-vs-`HostName`-IP trap — add an IP entry
  only after confirming the presented key exactly matches the recorded hostname
  key.
- Guide + skill: USB-C hub reader enumeration lag; contact-slot `TRANSPORT` with
  working contactless is expected on OMNIKEY 5422, use the working interface.
- Safety boundaries unchanged: no enrollment, reset, provisioning, applet/PIN
  change, or key generation during recovery.
- `UNVERIFIED`: other distros, OpenSSH versions, readers, cards, and host aliases.
