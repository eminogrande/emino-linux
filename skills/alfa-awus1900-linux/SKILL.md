---
name: alfa-awus1900-linux
description: Set up and troubleshoot an Alfa AWUS1900 / RTL8814AU USB Wi-Fi adapter on native Linux, including fresh OS installs, USB-C hubs, NetworkManager, changing USB interface names, in-tree rtw88_8814au, and built-in Wi-Fi fallback. Use for Alfa, AWUS1900, RTL8814AU, 0bda:8813, or an Alfa antenna not working on Linux.
metadata:
  created: "2026-12-14"
  verified: "2026-12-14; Omarchy x86_64; Linux 7.3.6-11-omarchy"
---

# Alfa AWUS1900 on native Linux

Read the full [Emino Linux Alfa guide](../../docs/alfa-awus1900.md) for evidence and
commands. This is the directly attached native Linux path, not the macOS QEMU/DKMS
setup and not a smart-card task.

## Rules

1. Identify the adapter and current interface before changing anything. USB path
   names such as `wlp0s20f0u2u3` change when moving ports.
2. Check the in-tree `rtw88_8814au` driver first. Do not automatically install the
   `morrownr/8814au` DKMS driver, replace firmware, or force USB mode switching.
3. Never place a Wi-Fi password in chat, argv, shell history, environment, or logs.
   After a clean install, use `nmcli --ask`; saved profiles are not in this repo.
4. Activating the same saved profile on Alfa may disconnect built-in Wi-Fi. Do not
   delete or rewrite that profile merely to switch interfaces.
5. Do not run a full OS upgrade as a side effect. On Omarchy, full upgrades belong
   to `omarchy update`; elsewhere use the distro's own explicit update process.
6. Distinguish the Alfa (`0bda:8813`) from the OMNIKEY smart-card reader
   (`076b:5422`) and other USB devices.

## 1. Discover the current device

```sh
nmcli device status
ip -brief link
```

Set the current second Wi-Fi interface for this shell only:

```sh
IF=wlpREPLACE_WITH_CURRENT_NAME
```

Identify USB without assuming `lsusb` exists:

```sh
for d in /sys/bus/usb/devices/*; do
  if [ -r "$d/idVendor" ] && [ "$(cat "$d/idVendor")" = 0bda ] \
      && [ "$(cat "$d/idProduct")" = 8813 ]; then
    printf 'Alfa USB device: %s\n' "${d##*/}"
    for f in manufacturer product speed; do
      [ ! -r "$d/$f" ] || { printf '%s: ' "$f"; cat "$d/$f"; }
    done
  fi
done
```

Expected identity: Realtek `0bda:8813`, normally `802.11ac NIC`.

Verify the driver:

```sh
realpath "/sys/class/net/$IF/device"
cat "/sys/class/net/$IF/device/uevent"
modinfo rtw88_8814au
```

`DRIVER=rtw88_8814au` and a `0BDA:8813` module alias confirm the native path. If the
module is absent on another distro/kernel, inspect that distro's support rather
than assuming the old verified package path applies.

## 2. Scan and connect

```sh
nmcli device wifi list ifname "$IF" --rescan yes
```

For a new network after reinstalling:

```sh
SSID='REPLACE_WITH_NETWORK_NAME'
nmcli --ask device wifi connect "$SSID" ifname "$IF"
```

Enter the password only at the interactive prompt. Do not publish the actual SSID
or password in this public repository.

For an authorized restored NetworkManager profile:

```sh
PROFILE='REPLACE_WITH_SAVED_PROFILE_NAME'
nmcli --fields connection.autoconnect,connection.interface-name \
  connection show "$PROFILE"
nmcli connection up "$PROFILE" ifname "$IF"
```

If a USB reconnect makes an old interface name disappear, rediscover it with
`nmcli device status`; do not reset networking.

## 3. Verify the Alfa itself

```sh
nmcli device status
nmcli --fields GENERAL.CONNECTION,GENERAL.HWADDR,IP4.ADDRESS,IP4.GATEWAY \
  device show "$IF"
iw dev "$IF" link
ping -I "$IF" -c 3 -W 3 1.1.1.1
```

Require all of these before claiming success:

- NetworkManager reports the Alfa connected.
- `iw` shows the expected access point and signal.
- The interface has an IPv4 address and gateway.
- The interface-bound ping succeeds.

A connection through built-in Wi-Fi or Ethernet is not Alfa evidence. A sampled
radio link rate is not an end-to-end throughput test.

## 4. Restore built-in Wi-Fi

An autoconnect profile not tied to the Alfa should let built-in Wi-Fi reconnect
after adapter removal, but the recorded physical fallback was not tested. Verify:

```sh
nmcli device status
```

If needed, discover the current built-in interface and activate the profile there:

```sh
INTERNAL=wlpREPLACE_WITH_BUILT_IN_NAME
nmcli connection up "$PROFILE" ifname "$INTERNAL"
```

## Troubleshooting

| Observation | Next action |
|---|---|
| Interface name changed | Rediscover with `nmcli device status`; USB paths affect names. |
| Firmware errors | Run `journalctl -b --no-pager -k -g 'rtw88|8814|firmware|usb'`; try the known-working hub/port before driver changes. |
| Repeated USB re-enumeration | Inspect hub/cable/port and USB disconnects; stop using stale interface names. |
| Disappointing throughput | Check USB `speed`: `480` is USB 2.0 and limits host throughput. |
| Built-in Wi-Fi disconnected | Reconnect it explicitly if the same profile moved to Alfa. |
| No saved profile after reinstall | Expected; use `nmcli --ask`, not a password in argv. |

## Evidence boundary

On 2026-12-14, Omarchy/Linux `7.3.6-11-omarchy` used its in-tree
`rtw88_8814au` driver with no Wi-Fi driver installation. A USB-C hub path scanned
2.4 and 5 GHz, connected on 2.4 GHz, and passed a three-packet interface-bound
internet test with 0% loss. The sampled link was 40 MHz, RX 216 Mb/s, TX 300 Mb/s,
signal `-52 dBm`; USB reported `480` (USB 2.0).

That validates one host/hub/port only. No monitor-mode, injection, 5 GHz
association, maximum-throughput, or physical fallback test was performed. Other
kernels, distros, hubs, ports, and adapter batches remain **UNVERIFIED**.
