- [Handbook](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Kernel)
- [Gentoo wiki](https://wiki.gentoo.org/wiki/Kernel)
- [Gentoo wiki Linux firmware](https://wiki.gentoo.org/wiki/Linux_firmware)
- [Gentoo Kernel Config Guide](https://wiki.gentoo.org/wiki/Kernel/Gentoo_Kernel_Configuration_Guide)
- [Hardware detection software](https://wiki.gentoo.org/wiki/Hardware_detection)

Get the kernel:
```bash
emerge --ask gentoo-sources
emerge --ask gentoo-firmware
```

Get some tools
```bash
emerge -av lshw lspci lsusb pciutils
```
