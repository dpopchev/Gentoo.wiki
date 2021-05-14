[`parted` does not create filesystems, only uses the info to optimize partitions.](https://wiki.archlinux.org/title/Parted#Partition_schemes)


```bash
mkfs.vfat -F 32 /dev/sda1   # efi
mkfs.ext4 /dev/sda3         # / of gentoo
mkswap /dev/sda2            # swap
```
