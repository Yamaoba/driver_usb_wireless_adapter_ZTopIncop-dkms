# ZTop ZT9101 DKMS Driver for Debian

[![standard-readme compliant](https://img.shields.io/badge/readme%20style-standard-brightgreen.svg?style=flat-square)](https://github.com/RichardLitt/standard-readme)
![Linux](https://img.shields.io/badge/Linux-6.x-blue)
![Debian](https://img.shields.io/badge/Debian-13-red)
![DKMS](https://img.shields.io/badge/DKMS-Supported-success)
![License](https://img.shields.io/badge/License-GPL--2.0-green)

A modern DKMS-enabled Debian package for ZTop ZT9101 USB wireless adapters.

Unlike the original vendor release, this repository focuses on seamless integration with Debian by providing DKMS support, automatic kernel rebuilds, module autoloading, firmware configuration, and Debian packaging.

---

## Table of Contents

- [Background](#background)
- [Upstream](#upstream)
- [Features](#features)
- [Repository Structure](#repository-structure)
- [Requirements](#requirements)
- [Install](#install)
- [Configuration](#configuration)
- [Usage](#usage)
- [Verification](#verification)
- [Building](#building)
- [Branches](#branches)
- [Maintainers](#maintainers)
- [Contributing](#contributing)
- [License](#license)

---

## Background

The original ZTop Linux driver was distributed as a standalone vendor source tree.

Although functional, it requires manual compilation and installation whenever the Linux kernel is updated.

This repository modernizes the driver by integrating it with Debian's DKMS infrastructure.

Advantages include:

- Automatic rebuild after kernel updates
- Debian package (.deb)
- Automatic module installation
- Automatic depmod
- Automatic module loading
- Firmware configuration
- Cleaner installation and removal
- Easier maintenance

The goal of this project is **stability and ease of use**, making the driver behave like a native Debian kernel module.

---

## Upstream

This project is based on the original vendor driver.

There is another actively maintained upstream repository with newer hardware compatibility:

https://github.com/yjun123/ZT9101_vendor_linux_driver

you can use this if your hardware is newer and uses kernel 7.1.x and there is also some patch and fixing that been addressed in his repository.

---

## Features

- Linux 6.x tested
- Debian 13 (Trixie) compatible
- DKMS support
- Automatic rebuild after kernel upgrades
- Automatic module installation
- Automatic depmod
- Automatic module signing
- Automatic module loading
- Firmware configuration
- nl80211 support
- Station (STA)
- Access Point (AP)
- Monitor Mode
- WPA/WPA2
- Kbuild compatible
- Easy installation and removal

---

## Requirements

- Debian 13 (Trixie) or newer
- DKMS
- Linux headers
- build-essential

Install build dependencies:

```bash
sudo apt install \
    build-essential \
    debhelper \
    dh-dkms \
    dkms \
    linux-headers-$(uname -r)
```

---

## Install

Install the generated package:

```bash
sudo apt install ./zt9101-dkms_1.0-1_all.deb
```

or

```bash
sudo dpkg -i zt9101-dkms_1.0-1_all.deb
sudo apt -f install
```

During installation DKMS automatically builds the module for every installed kernel.

---

## Configuration

Driver configuration:

```
/etc/zt9101.cfg
```

Example:

```ini
fw=/etc/fw/ZT9101_fw_c1ab8ba.bin
fw1=/etc/fw/ZT9101V30_fw_8546b3a.bin

ifname=wlan0
if2name=p2p0

channelplan=12
work_mode=sta
ssid=ZT9101

channel=1
bw=40M

ba_func_tx=1
ba_func_rx=1
scan_ch_to=50
scan_prb_times=2
scan_que_deep=64
scan_que_node_ttl=10
ars_policy=0
max_ampdu_len_ulimit=3
wlan_guard=1
rf_power1=1
rf_power2=1
vco_cur=31
sdio_clk_pwr_save=0
```

Module options:

```
/etc/modprobe.d/zt9101.conf
```

Example:

```
options zt9101_ztopmac_usb cfg=/etc/zt9101.cfg
```

Automatic loading:

```
/etc/modules-load.d/zt9101.conf
```

```
zt9101_ztopmac_usb
```

Firmware location:

```
/etc/fw/
```

Required firmware:

```
ZT9101_fw_c1ab8ba.bin
ZT9101V30_fw_8546b3a.bin
```

---

## Usage

Load manually:

```bash
sudo modprobe zt9101_ztopmac_usb
```

Unload:

```bash
sudo modprobe -r zt9101_ztopmac_usb
```

DKMS status:

```bash
dkms status
```

---

## Verification

Check DKMS:

```bash
dkms status
```

Check module:

```bash
modinfo zt9101_ztopmac_usb
```

Verify module is loaded:

```bash
lsmod | grep zt9101
```

Verify configuration:

```bash
cat /sys/module/zt9101_ztopmac_usb/parameters/cfg
```

Kernel log:

```bash
journalctl -k | grep zt9101
```

Network interface:

```bash
ip link
```

or

```bash
iw dev
```

---

## Building

Clone repository:

```bash
git clone https://github.com/<username>/driver_usb_wireless_adapter_ZTopIncop-dkms.git
cd driver_usb_wireless_adapter_ZTopIncop-dkms
```

Build package:

```bash
dpkg-buildpackage -us -uc -b
```

The generated package will be placed in the parent directory:

```
../zt9101-dkms_1.0-1_all.deb
```

---

## Branches

| Branch | Description |
|---------|-------------|
| **main** | Main development branch |
| **dkms** | DKMS-ready source tree |
| **debian-package** | Debian packaging and release branch |
| **legacy** | Original vendor source without modifications |

---

## Maintainers

**Aoba Yamashiro**

---

## Contributing

Contributions are welcome.

Please open an issue before submitting large changes.

Useful information when reporting bugs:

- Debian version
- Kernel version
- DKMS version
- Output of `dkms status`
- Output of `modinfo zt9101_ztopmac_usb`
- Kernel log (`journalctl -k`)
- USB information (`lsusb -v`)

---

## License

This project follows the same license as the original vendor source.

See the LICENSE file for details.

---

## Images  
![ZTopInc WiFi Adapter](https://github.com/apris2/driver_usb_wireless_adapter_ZTopIncop/raw/main/IMG1.jpg)  
![ZTopInc WiFi Adapter](https://github.com/apris2/driver_usb_wireless_adapter_ZTopIncop/raw/main/IMG2.jpg)  

---  
