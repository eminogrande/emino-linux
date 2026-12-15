---
name: alfa-awus1900-linux
description: Set up and troubleshoot an Alfa AWUS1900 / RTL8814AU USB Wi-Fi adapter on native Linux, including fresh OS installs, USB-C hubs, NetworkManager, changing USB interface names, in-tree rtw88_8814au, and built-in Wi-Fi fallback. Use for Alfa, AWUS1900, RTL8814AU, 0bda:8813, or an Alfa antenna not working on Linux.
metadata:
  created: "2026-12-14"
  verified: "2026-12-15; Omarchy Linux 7.3.6-11-omarchy (in-tree) & Debian 13 trixie Linux 6.12.121+deb13-amd64 (lwfinger/rtw88 DKMS)"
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

`DRIVER=rtw88_8814au` (in-tree) or `DRIVER=rtw_8814au` (`lwfinger/rtw88` DKMS) and a
`0BDA:8813` module alias confirm the driver path.

### Older kernels without in-tree `rtw88_8814au` (verified on Debian 13 / Linux 6.12)

If `modinfo rtw88_8814au` returns not found (kernels before 6.16), install the
downstream mainline backport `lwfinger/rtw88` via DKMS (not the legacy vendor
`morrownr/8814au` driver):

```sh
sudo apt-get update
sudo apt-get install -y "linux-headers-$(uname -r)" linux-headers-amd64 dkms build-essential git
sudo git clone --depth 1 https://github.com/lwfinger/rtw88.git /usr/local/src/rtw88
cd /usr/local/src/rtw88
sudo dkms install "$PWD"
sudo make install_fw
sudo cp rtw88.conf /etc/modprobe.d/
sudo modprobe rtw_8814au
```

If Secure Boot is enabled, enroll `/var/lib/dkms/mok.pub` with `mokutil --import`
and reboot. Note that `rtw88.conf` enables `switch_usb_mode=y` (USB 3.0 on direct
ports); on a USB 2.0 hub port it stays at `480` Mb/s.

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

## 4. Automatic Alfa ↔ built-in Wi-Fi handoff (optional, verified on Debian 13)

To make the Alfa automatically become the active Wi-Fi whenever plugged in (on any
direct port or USB-C hub) and fall back to built-in PCI Wi-Fi when unplugged:

1. Install a state-based switch script `/usr/local/sbin/alfa-wifi-switch` (locked
   with `flock`, 2s settle delay for USB 2→3 mode switch) that detects `0bda:8813`
   and PCI wireless via sysfs:
   - If `speedbond-bin` is running, exit early so both Wi-Fi interfaces stay up for
     multi-link bonding.
   - If Alfa is present: set `autoconnect no` on built-in Wi-Fi, disconnect it, and
     activate the previous profile UUID (or auto-select) on the Alfa interface,
     re-enabling built-in Wi-Fi if Alfa fails to connect.
   - If Alfa is absent: set `autoconnect yes` on built-in Wi-Fi and reconnect it.
2. Wrap it in `/etc/systemd/system/alfa-wifi-switch.service` (`Type=oneshot`,
   `After=NetworkManager.service`, enabled for `multi-user.target`).
3. Trigger it from `/etc/udev/rules.d/99-alfa-wifi-switch.rules` on `net` add/remove
   (`ENV{ID_VENDOR_ID}=="0bda"`, `ENV{ID_MODEL_ID}=="8813"`) and `usb` remove
   (`ENV{PRODUCT}=="bda/8813/*"`).

## 5. Restore built-in Wi-Fi manually

If not using the automatic handoff service, verify fallback after removal:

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
| Repeated "Activation of network connection failed" popups on USB-C hub | Check `nmcli device status` for a `cdc_ether` hub Ethernet device (`enx...`) reporting carrier-up with no cable plugged in; silence DHCP retries without disabling LAN: `nmcli connection modify "<profile>" connection.autoconnect no && nmcli device disconnect <dev>`. When you later plug in an Ethernet cable, activate it on demand (`nmcli connection up "<profile>"` or via the desktop network menu). Both hub Ethernet and Alfa can run simultaneously on the hub (sharing its 480 Mb/s USB 2.0 bus and power); move Alfa to a direct laptop port if you want full unshared throughput/power. |
| No saved profile after reinstall | Expected; use `nmcli --ask`, not a password in argv. |

## Evidence boundary

- **2026-12-14 (Omarchy / Linux `7.3.6-11-omarchy`):** in-tree `rtw88_8814au` with no
  driver installation; USB-C hub (`480` Mb/s), 2.4/5 GHz scan, 2.4 GHz link (40 MHz,
  RX 216 / TX 300 Mb/s, `-52 dBm`), 3/3 ICMP `0%` loss.
- **2026-12-15 (Debian 13 trixie / Linux `6.12.121+deb13-amd64`):** `lwfinger/rtw88`
  DKMS `0.6` (`rtw_8814au`, firmware `33.6.0`), Secure Boot disabled. Verified on
  both direct USB 3.0 port (`5000` Mb/s) and 6-port USB-C hub (`480` Mb/s, RX 270 /
  TX 300 Mb/s, `-62 dBm`, 3/3 ICMP `0%` loss), plus physical unplug/replug automatic
  handoff to/from built-in PCI Wi-Fi.

No monitor-mode, packet injection, 5 GHz association, or maximum-throughput benchmark
was performed. Other kernels, distros, hubs, ports, and adapter batches remain
**UNVERIFIED**.
