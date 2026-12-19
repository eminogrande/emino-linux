# Alfa Wi-Fi auto switch (em@emino, Debian 13)

Installed copies of the files that make the Alfa AWUS1900 (`0bda:8813`) the
active Wi-Fi whenever it is plugged in, and fall back to the built-in Wi-Fi when
it is unplugged. The script exits early while `speedbond-bin` runs, so both
interfaces stay up for bonding.

| Installed path | Purpose |
| --- | --- |
| `/usr/local/sbin/alfa-wifi-switch` | The switch script (`flock`, 2 s settle delay for the USB 2→3 mode switch). |
| `/etc/systemd/system/alfa-wifi-switch.service` | `Type=oneshot`, `After=NetworkManager.service`, enabled for `multi-user.target`. |
| `/etc/udev/rules.d/99-alfa-wifi-switch.rules` | Triggers the service on `net` add/remove and `usb` remove for the Alfa. |

Install:

    sudo install -m 755 alfa-wifi-switch /usr/local/sbin/
    sudo install -m 644 alfa-wifi-switch.service /etc/systemd/system/
    sudo install -m 644 99-alfa-wifi-switch.rules /etc/udev/rules.d/
    sudo systemctl daemon-reload && sudo udevadm control --reload-rules
    sudo systemctl enable alfa-wifi-switch.service

No Wi-Fi password is stored in these files; the script only activates an
existing NetworkManager profile.
