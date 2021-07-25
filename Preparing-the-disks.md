# Preparing the disks

Resources

- [Handbook](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Disks)

The wiki presumes typical partition setup:

- GPT table
- EFI partition of 512MB
- linux-swap of size of the RAM
- '/' is mounted at single partition

## Previous step

[Configuring the network](https://github.com/dpopchev/Gentoo/wiki/Configuring-the-network)

## Recommended

Partition and create filesystems using `gparted`

## Manual

Steps to partition using `parted` and creation of filesystems with `mkfs.*`.

### Partitioning

Resources:

- [Handbook](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Disks#Partitioning_the_disk_with_GPT_for_UEFI)
- [Grub](https://wiki.gentoo.org/wiki/GRUB2#UEFI_with_GPT)

Target partitioning
- GPT table
- EFI system, FAT32, ~256M
- Linux swap, ~ available RAM
- Root and others, ext4

Notes:
- [Alternative solutions for partitioning](https://wiki.gentoo.org/wiki/Partition)
- [Partition tool `parted`](https://wiki.archlinux.org/title/Parted)
- [On optimal partitioning](https://rainbow.chard.org/2013/01/30/how-to-align-partitions-for-best-performance-using-parted/)
- [Swap disabaling line inspired by](https://stackoverflow.com/a/35165216/3169522)
- see grub link, may not need mount /boot, but sub dir of boot, e.g. efi, to vfat

List storage devices with their filesystem types.
```bash
lsblk -o +fstype,label   
```

Disable any swap partition that is active.
```bash 
test $(swapon --summary | head --bytes=1 | wc --bytes) -ne 0 \
  && swapoff $(swapon -s | grep --perl-regexp --only-matching '\/dev\/sd\w+')
```

Make sure you have booted with a UEFI machine if you choose ‘gpt’. 
```bash
ls /sys/firmware | grep --perl-regexp --quiet '\befi\b && echo 'Safe to poceed with GPT table'
```
If the command above does not say it safe, you should reserch more

Set gpt table on target disc.
```bash
parted /dev/${TARGET_DISC} mklabel gpt 
```
Subsequent commands will assume sda.

Partition
```bash
parted /dev/sda mkpart efi fat32 1MiB 512MiB set 1 esp on
parted /dev/sda mkpart swap linux-swap 512MiB 8GiB
parted /dev/sda mkpart gentoo ext4 8GiB 100%
```

[`parted` does not create filesystems, only uses the info to optimize partitions.](https://wiki.archlinux.org/title/Parted#Partition_schemes)

### Create filesystems

```bash
mkfs.vfat -F 32 /dev/sda1   # efi
mkfs.ext4 /dev/sda3         # / of gentoo
mkswap /dev/sda2            # swap
```

### Root and swap

[Handbook](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Disks#Activating_the_swap_partition)

Activate swap
```bash
swapon /dev/sda2    
```

Mount root partition
```bash
mkdir --parents /mnt/gentoo && mount /dev/sda3 /mnt/gentoo 
```

## Next step

[Install stage tarball](https://github.com/dpopchev/Gentoo/wiki/Install-stage-tarball)
