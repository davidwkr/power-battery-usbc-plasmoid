# Power & Battery with USB-C

Copyright © 2026 David (davidwkr) for the USB-C additions and original
supporting code. Upstream KDE code remains copyright its respective authors.
File-level SPDX notices specify the applicable licenses; license texts are
included in `LICENSES/`.

Developed with AI assistance.

A local copy of KDE PowerDevil 6.7.4's Power & Battery applet with USB-C
Power Delivery and Thunderbolt information added to the stock interface.
Original KDE authorship and SPDX license notices are retained in the sources.

The applet retains power profiles, battery details, and sleep-inhibition
controls. Charger voltage, current and calculated contract wattage are read
from Linux power_supply sysfs; these values are not real-time wall-power
measurements. Dock authorization and link information come from Thunderbolt
sysfs. Dock-only fields are hidden for standalone USB-C chargers.

## Installation and limitations

This is currently a personal Plasma 6.7 installation, not a portable package.
Copy `plasmoid/` to the user plasmoid directory as
`local.powerandbattery.usbpd`, and install `scripts/read-usb-pd-status` as an
executable helper. Install `scripts/rebind-acer-ucsi-privileged` as a root-owned
executable at `/usr/local/libexec/rebind-acer-ucsi`, and
`scripts/rebind-usb-c-power` at `/home/blackbox/.local/bin/rebind-usb-c-power`.
The widget shows a recovery button while the battery is charging and UCSI
power data is missing. Clicking it asks for administrator authorization through
`pkexec`, briefly rebinds the Acer UCSI device, and reports whether the power
reading returns. The rebind can briefly disconnect USB-C devices and dock
connections. The helper checks this laptop's model and BIOS before acting.
The helper paths in `contents/ui/main.qml` currently point to this user's home;
adjust them for another user.
Reload Plasma and add **Power & Battery with USB-C**.

The popup's **Put the monitors to sleep** button runs `scripts/monitors-toggle`,
installed as `/home/blackbox/.local/bin/monitors-toggle`. It powers the screens
off with `kscreen-doctor --dpms off` (Wayland only), so the outputs stay enabled
in KScreen and the layout is kept; any mouse or keyboard input wakes them.

The applet uses installed KDE private battery APIs and plasma5support.
Compatibility with other Plasma versions is not established. The reader
currently selects the first Thunderbolt device and first online UCSI supply;
multiple-dock/charger association is not supported. Unavailable UCSI telemetry
is not proof that a charger is disconnected.

Source base: https://invent.kde.org/plasma/powerdevil/-/tree/v6.7.4/applets/batterymonitor
