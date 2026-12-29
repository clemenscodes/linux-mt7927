# MT7927 Linux WiFi driver (Patch + NixOS module)

- `nixosModules.default` with `mt7927.enable` adds the firmware of WiFi and Bluetooth to `hardware.firmware`.
- The patched `mt76` and Bluetooth modules are built only for a kernel older than Linux 7.2. From 7.2 on, `mt7925e` carries the PCI identifier 14C3:7927 and `btusb` the USB identifier 0489:E13A, and the patches no longer apply.
- Linux 7.2 asks for the Bluetooth firmware under `mediatek/mt7927/`, older patched kernels under `mediatek/mt6639/`, so `mt7927-bt-firmware` installs the file under both.
- `packages.x86_64-linux.mt7927-wlan-firmware` and `packages.x86_64-linux.mt7927-bt-firmware` are the firmware packages on their own.
