再現方法が不明。コントローラーを変えたり、ラズパイ本体を取り替えても起きた。ケーブルも関係なさそう。今度ちゃんと検証する。

```
Nov 27 21:14:25 ras1 kernel: usb 1-1.1: new full-speed USB device number 13 using xhci_hcd
Nov 27 21:14:25 ras1 kernel: usb 1-1.1: New USB device found, idVendor=057e, idProduct=2009, bcdDevice= 2.00
Nov 27 21:14:25 ras1 kernel: usb 1-1.1: New USB device strings: Mfr=1, Product=2, SerialNumber=3
Nov 27 21:14:25 ras1 kernel: usb 1-1.1: Product: Pro Controller
Nov 27 21:14:25 ras1 kernel: usb 1-1.1: Manufacturer: Nintendo Co., Ltd.
Nov 27 21:14:25 ras1 kernel: usb 1-1.1: SerialNumber: 000000000001
Nov 27 21:14:25 ras1 kernel: input: Nintendo Co., Ltd. Pro Controller as /devices/platform/scb/fd500000.pcie/pci0000:00/0000:00:00.0/0000:01:00.0/usb1/1-1/1-1.1/1-1.1:1.0/0003:057E:2009.000B/input/input10
Nov 27 21:14:25 ras1 kernel: hid-generic 0003:057E:2009.000B: input,hidraw0: USB HID v1.11 Joystick [Nintendo Co., Ltd. Pro Controller] on usb-0000:01:00.0-1.1/input0
Nov 27 21:14:25 ras1 mtp-probe[932]: checking bus 1, device 13: "/sys/devices/platform/scb/fd500000.pcie/pci0000:00/0000:00:00.0/0000:01:00.0/usb1/1-1/1-1.1"
Nov 27 21:14:25 ras1 mtp-probe[932]: bus: 1, device: 13 was not an MTP device
Nov 27 21:14:25 ras1 systemd-udevd[930]: Process '/usr/sbin/th-cmd --socket /var/run/thd.socket --passfd --udev' failed with exit code 1.
Nov 27 21:14:25 ras1 systemd-udevd[929]: Process '/usr/sbin/th-cmd --socket /var/run/thd.socket --passfd --udev' failed with exit code 1.
Nov 27 21:14:25 ras1 mtp-probe[936]: checking bus 1, device 13: "/sys/devices/platform/scb/fd500000.pcie/pci0000:00/0000:00:00.0/0000:01:00.0/usb1/1-1/1-1.1"
Nov 27 21:14:25 ras1 mtp-probe[936]: bus: 1, device: 13 was not an MTP device
Nov 27 21:14:28 ras1 kernel: usb 1-1.1: USB disconnect, device number 13
Nov 27 21:14:29 ras1 kernel: usb 1-1.1: new full-speed USB device number 14 using xhci_hcd
Nov 27 21:14:29 ras1 kernel: usb 1-1.1: New USB device found, idVendor=057e, idProduct=2009, bcdDevice= 2.00
Nov 27 21:14:29 ras1 kernel: usb 1-1.1: New USB device strings: Mfr=1, Product=2, SerialNumber=3
Nov 27 21:14:29 ras1 kernel: usb 1-1.1: Product: Pro Controller
Nov 27 21:14:29 ras1 kernel: usb 1-1.1: Manufacturer: Nintendo Co., Ltd.
Nov 27 21:14:29 ras1 kernel: usb 1-1.1: SerialNumber: 000000000001
Nov 27 21:14:29 ras1 kernel: input: Nintendo Co., Ltd. Pro Controller as /devices/platform/scb/fd500000.pcie/pci0000:00/0000:00:00.0/0000:01:00.0/usb1/1-1/1-1.1/1-1.1:1.0/0003:057E:2009.000C/input/input11
Nov 27 21:14:29 ras1 kernel: hid-generic 0003:057E:2009.000C: input,hidraw0: USB HID v1.11 Joystick [Nintendo Co., Ltd. Pro Controller] on usb-0000:01:00.0-1.1/input0
Nov 27 21:14:29 ras1 mtp-probe[981]: checking bus 1, device 14: "/sys/devices/platform/scb/fd500000.pcie/pci0000:00/0000:00:00.0/0000:01:00.0/usb1/1-1/1-1.1"
Nov 27 21:14:29 ras1 mtp-probe[981]: bus: 1, device: 14 was not an MTP device
Nov 27 21:14:29 ras1 systemd-udevd[930]: Process '/usr/sbin/th-cmd --socket /var/run/thd.socket --passfd --udev' failed with exit code 1.
Nov 27 21:14:29 ras1 systemd-udevd[929]: Process '/usr/sbin/th-cmd --socket /var/run/thd.socket --passfd --udev' failed with exit code 1.
Nov 27 21:14:29 ras1 mtp-probe[985]: checking bus 1, device 14: "/sys/devices/platform/scb/fd500000.pcie/pci0000:00/0000:00:00.0/0000:01:00.0/usb1/1-1/1-1.1"
Nov 27 21:14:29 ras1 mtp-probe[985]: bus: 1, device: 14 was not an MTP device
Nov 27 21:14:34 ras1 bash[931]: PBMを起動しています
Nov 27 21:14:35 ras1 kernel: dwc2 fe980000.usb: bound driver configfs-gadget
Nov 27 21:14:35 ras1 kernel: dwc2 fe980000.usb: new device is full-speed
Nov 27 21:14:35 ras1 kernel: dwc2 fe980000.usb: new device is high-speed
Nov 27 21:14:35 ras1 kernel: dwc2 fe980000.usb: new address 3
Nov 27 21:14:35 ras1 kernel: dwc2 fe980000.usb: bound driver configfs-gadget
Nov 27 21:14:35 ras1 kernel: dwc2 fe980000.usb: new device is full-speed
```