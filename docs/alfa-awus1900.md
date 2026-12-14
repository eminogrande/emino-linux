# Alfa AWUS1900 on native Linux

Verified on **2026-12-14** with a directly attached Alfa AWUS1900 / RTL8814AU
adapter. This is the native Linux path, separate from the macOS QEMU/DKMS project.

## Verified result

| Item | Observation |
|---|---|
| Host | Omarchy x86_64 |
| Kernel | Linux `7.3.6-11-omarchy` |
| USB identity | Realtek `0bda:8813`, `802.11ac NIC` |
| Driver | In-tree `rtw88_8814au` (`intree: Y`) |
| Module | `kernel/drivers/net/wireless/realtek/rtw88/rtw88_8814au.ko.zst` |
| Firmware report | Version `33.6.0`, H2C version `6` |
| Working physical path | USB-C hub, reported speed `480` (USB 2.0) |
| Scan | Both 2.4 GHz and 5 GHz access points visible |
| Connected link sampled | 2.4 GHz, 40 MHz; RX 216 Mb/s, TX 300 Mb/s |
| Signal sampled | `-52 dBm` |
| Internet check | 3/3 interface-bound ICMP responses, 0% loss |

No Wi-Fi driver, DKMS package, firmware replacement, USB mode switch, or
NetworkManager reset was needed in that run. These observations are not a maximum
throughput benchmark and do not qualify every kernel, hub, port, or adapter batch.
No monitor-mode, injection, 5 GHz association, or physical unplug/fallback test was
performed.

## Fresh-install requirements

Use NetworkManager and normal Linux wireless tools. The verified commands use
`nmcli`, `ip`, `iw`, `modinfo`, and `ping`; install the packages providing those
tools through your distro if absent. Do not perform a full OS upgrade merely to set
up the adapter.

This public guide contains no Wi-Fi password or saved NetworkManager profile. After
a clean install, use `nmcli --ask` and enter the password at its hidden prompt.
Never put the password in chat, command arguments, shell history, or logs.

## 1. Identify the current interface

USB-path-based interface names change when the adapter moves ports. Do not reuse an
old `wlp...` name without checking:

```sh
nmcli device status
ip -brief link
```

Look for a second device whose type is `wifi`, then set its **current** name for this
shell only:

```sh
IF=wlpREPLACE_WITH_CURRENT_NAME
```

Identify the USB device through sysfs, which works even when `lsusb` is absent:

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

Expected identity: Realtek `0bda:8813`, normally presented as `802.11ac NIC`.
Do not confuse this with an OMNIKEY smart-card reader or any other USB device.

## 2. Check the existing kernel driver first

```sh
realpath "/sys/class/net/$IF/device"
cat "/sys/class/net/$IF/device/uevent"
modinfo rtw88_8814au
```

`DRIVER=rtw88_8814au` in the interface's uevent data and a `0BDA:8813` alias in
`modinfo` confirm the native in-tree path. On the verified host, no additional
driver installation was necessary.

Do not automatically install the `morrownr/8814au` DKMS driver, force USB mode
switching, replace firmware, or reset NetworkManager. If the module is missing on a
different distro/kernel, first check that distro's kernel and firmware support;
that path remains unverified here.

For relevant kernel evidence:

```sh
journalctl -b --no-pager -k -g 'rtw88|8814|firmware|usb'
```

## 3. Scan through NetworkManager

```sh
nmcli device wifi list ifname "$IF" --rescan yes
```

Use the interface-specific scan rather than a repeated background `iw scan`. If the
old interface name disappears after a USB reconnect, return to `nmcli device status`
and discover the new name instead of resetting networking.

## 4. Connect without exposing the password

For a new network after reinstalling:

```sh
SSID='REPLACE_WITH_NETWORK_NAME'
nmcli --ask device wifi connect "$SSID" ifname "$IF"
```

Type the password only at the interactive prompt. The SSID variable is a placeholder;
do not publish your actual network names in this repository.

If you deliberately restored an authorized NetworkManager profile from private
backup, activate that profile without displaying secrets:

```sh
PROFILE='REPLACE_WITH_SAVED_PROFILE_NAME'
nmcli --fields connection.autoconnect,connection.interface-name \
  connection show "$PROFILE"
nmcli connection up "$PROFILE" ifname "$IF"
```

Activating the same saved profile on the Alfa may disconnect built-in Wi-Fi. Do not
delete or rewrite the profile merely to switch interfaces.

## 5. Verify the actual Alfa path

```sh
nmcli device status
nmcli --fields GENERAL.CONNECTION,GENERAL.HWADDR,IP4.ADDRESS,IP4.GATEWAY \
  device show "$IF"
iw dev "$IF" link
ping -I "$IF" -c 3 -W 3 1.1.1.1
```

Success requires all of these:

- NetworkManager says the Alfa interface is connected.
- `iw dev "$IF" link` shows the expected access point and signal.
- The interface has an IPv4 address and gateway.
- The interface-bound ping succeeds.

A route or ping through another interface is not proof that the Alfa works. A radio
link-rate sample is also not an end-to-end throughput benchmark.

## 6. Restore built-in Wi-Fi

If the profile has `connection.autoconnect: yes` and is not tied to the Alfa,
removing the adapter should allow built-in Wi-Fi to reconnect automatically. That
physical fallback was **not tested** in the recorded run; verify it on the new host:

```sh
nmcli device status
```

If automatic fallback fails, discover the built-in interface and explicitly activate
the profile there:

```sh
INTERNAL=wlpREPLACE_WITH_BUILT_IN_NAME
nmcli connection up "$PROFILE" ifname "$INTERNAL"
```

For a new network not stored in a profile, reconnect through NetworkManager's normal
interactive flow.

## Troubleshooting

| Observation | Next action |
|---|---|
| Old interface name missing | Re-read `nmcli device status`; USB port paths affect predictable names. |
| Driver loads but firmware errors appear | Inspect the kernel log; try the known-working hub/port before replacing drivers. |
| Adapter repeatedly re-enumerates | Inspect USB disconnects and check the hub, cable, and port; stop using stale interface names. |
| Connection works but throughput disappoints | Check USB `speed`: `480` means USB 2.0 and limits host throughput. |
| Built-in Wi-Fi disconnects when Alfa connects | This can happen when the same profile switches interfaces; reconnect the built-in interface explicitly. |
| No saved profile after reinstall | Expected: profiles are not in this repo. Use `nmcli --ask` and the real password prompt. |

Agent runbook: [`skills/alfa-awus1900-linux/SKILL.md`](../skills/alfa-awus1900-linux/SKILL.md).

Canonical project and macOS VM path:
[eminogrande/alfa-awus1900-apple-silicon](https://github.com/eminogrande/alfa-awus1900-apple-silicon).
