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
emerge -av lshw pciutils usbutils
```

Menuconfig key strokes
- `?` -- Option description and tips/Help
- `up/down/left/right/PgUp/pgDn` -- navigate through the kernel features and menuconfig commands
- `Esc+Esc` -- exit or cancel command
- `Enter` -- activate command, or expand a branch 
- `y` -- compile and include this feature inside of the kernel
- `m` -- compile this feature as a module, separate from the kernel
- `n` -- do not compile feature
- `/` -- search configuration parameter;
    - `0-9` -- after search, jump to the config option the number is poinitnig
