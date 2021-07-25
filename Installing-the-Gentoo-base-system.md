# Previous step

[Install stage tarball](https://github.com/dpopchev/Gentoo/wiki/Install-stage-tarball)

# Resources

[Handbook](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Base)

# Mounting the filesystems

[Handbook](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Base#Mounting_the_necessary_filesystems)

## /proc

### Gentoo Live CD

```bash
mount --types proc /proc /mnt/gentoo/proc 
```

### non Gentoo Live CD

[Source](https://wiki.gentoo.org/wiki/Installation_alternatives#Installation_instructions)

```bash
mount -o bind /proc /mnt/gentoo/proc
```

## /sys

```bash
mount --rbind /sys /mnt/gentoo/sys 
mount --make-rslave /mnt/gentoo/sys 
```

## /dev

```bash
mount --rbind /dev /mnt/gentoo/dev 
mount --make-rslave /mnt/gentoo/dev 
```

## /dev/shm 

### Gentoo Live CD

Skip this section

### non Gentoo Live CD 

```bash
test -L /dev/shm && rm /dev/shm && mkdir /dev/shm 
mount --types tmpfs --options nosuid,nodev,noexec shm /dev/shm 
chmod 1777 /dev/shm
```

### Ubuntu live cd
[Source](https://wiki.gentoo.org/wiki/Installation_alternatives#Installation_instructions) regarding Python [bug](https://bugs.gentoo.org/496328) for broken `sem_open()`

```bash
mount --rbind /run/shm /mnt/gentoo/run/shm
```

# Copy DNS info

[Source](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Base#Copy_DNS_info)

```bash
cp --dereference /etc/resolv.conf /mnt/gentoo/etc/
```

# Chroot

[Handebook](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Base#Entering_the_new_environment)

## Gentoo Live CD
```bash
chroot /mnt/gentoo /bin/bash 
source /etc/profile 
export PS1="(chroot) ${PS1}"
```

## non Gentoo Live CD

[Source](https://wiki.gentoo.org/wiki/Installation_alternatives#Installation_instructions)

```bash
chroot /mnt/gentoo /bin/env -i TERM=$TERM /bin/bash 
env-update 
source /etc/profile 
export PS1="(chroot) $PS1" 
```

## Mount partitions

[Source](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Base#Mounting_the_boot_partition)

```bash
mount /dev/sda1 /boot
```

## Notice

**Subsequent commands assume working in the chroot env, if not otherwise said.**

# Portage ebuild repository

[Source](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Base#Configuring_Portage)

## Ebuild repository

[Source](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Base#Gentoo_ebuild_repository)

```bash
mkdir --parents /etc/portage/repos.conf
cp /usr/share/portage/config/repos.conf /etc/portage/repos.conf/gentoo.conf
```

## Installing and updating a Gentoo ebuild repository snapshot 

[Source](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Base#Installing_a_Gentoo_ebuild_repository_snapshot_from_the_web)

```bash
emerge-webrsync
emerge --sync --quiet
```

# Get some software

## Favorite editor

```bash
emerge -av vim
```

# Next step

[Localization](https://github.com/dpopchev/Gentoo/wiki/Localization)