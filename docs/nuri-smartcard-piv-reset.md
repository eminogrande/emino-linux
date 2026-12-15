# Nuri Card PIV SSH and full-reset boundary

The Nuri card's provisioned NIST PIV applet stores the PIV AUTH private key on-card. A fresh Linux host needs only the card, a PC/SC reader, `opensc-pkcs11`, and the already-authorized PIV public key. No local private handle file is required for this PIV path.

The first signature normally requires the PIV PIN. PC/SC/OpenSC may cache an earlier authorization, so no visible prompt does not prove that the card is PIN-less. Never guess or place the PIN in chat, shell arguments, logs, or repositories.

## Read-only host setup

```sh
sudo apt-get install -y opensc-pkcs11
ssh-keygen -D /usr/lib/x86_64-linux-gnu/opensc-pkcs11.so
```

Configure the host with the provider:

```sshconfig
Host <host-alias>
  HostName <host-or-address>
  User <user>
  PKCS11Provider /usr/lib/x86_64-linux-gnu/opensc-pkcs11.so
```

For agent-controlled inspection, the user may open a local ControlMaster so any PIN interaction remains in the user's terminal:

```sh
ssh -MNf -o ControlPath=/tmp/<host-alias>.sock <host-alias>
```

## Full-reset boundary

The card and this public GitHub documentation preserve the cryptographic private key, but they do not automatically recreate a server account, `authorized_keys`, installed packages, network configuration, or application data. Preserve a sanitized bootstrap backup and retain local-console access for restoring those items after a full reset. Never put private hostnames, addresses, credentials, or server transcripts in GitHub.

## Current session boundary

On 2026-12-15, the card reader was present and `ssh-keygen -D` exported the PIV AUTH public key. The Pi accepted that public key during SSH negotiation, but signing failed because this noninteractive agent process had no terminal for the PIV authorization prompt. Remote Pi inspection and Alfa-on-Pi verification therefore remain **UNVERIFIED** until an interactive/local ControlMaster succeeds.
