# Introduction

Gentoo installation cheat sheet with emphasize on code snippets and their sources.

General resources:

- [Handbook amd64](https://wiki.gentoo.org/wiki/Handbook:AMD64)
- [Gentoo downloads](https://www.gentoo.org/downloads/)
- [Gentoo mirrors](https://www.gentoo.org/downloads/mirrors)
- [Gentoo installation alternatives](https://wiki.gentoo.org/wiki/Installation_alternatives)

Installation steps follow mainly the Gentoo handbook, presuming amd64 architecture.

## First step

[Configuring the network](https://github.com/dpopchev/Gentoo/wiki/Configuring-the-networt)

# [Configuring the network](https://github.com/dpopchev/Gentoo/wiki/Configuring-the-network)

# [Preparing the disks](https://github.com/dpopchev/Gentoo/wiki/Preparing-the-disks)

- [Recommended](https://github.com/dpopchev/Gentoo/wiki/Preparing-the-disks#Recommended)
- [Partitioning](https://github.com/dpopchev/Gentoo/wiki/Preparing-the-disks#Partitioning)
- [Create filesystems](https://github.com/dpopchev/Gentoo/wiki/Preparing-the-disks#Create-filesystems)
- [Root and swap](https://github.com/dpopchev/Gentoo/wiki/Preparing-the-disks#Root-and-swap)

# [Install stage tarball](https://github.com/dpopchev/Gentoo/wiki/Install-stage-tarball)

- [Update date and time](https://github.com/dpopchev/Gentoo/wiki/Install-stage-tarball#Update-date-and-time)
- [Download tarball](https://github.com/dpopchev/Gentoo/wiki/Install-stage-tarball#Download-tarball)
- [Unpack tarball](https://github.com/dpopchev/Gentoo/wiki/Install-stage-tarball#Download-tarball)

# [Installing the Gentoo base system](https://github.com/dpopchev/Gentoo/wiki/Installing-the-Gentoo-base-system)
- [Mount filesystems](https://github.com/dpopchev/Gentoo/wiki/Installing-the-Gentoo-base-system#Mounting-the-filesystems)
- [Copy DNS info](https://github.com/dpopchev/Gentoo/wiki/Installing-the-Gentoo-base-system#Copy-DNS-info)
- [Chroot](https://github.com/dpopchev/Gentoo/wiki/Installing-the-Gentoo-base-system#Chroot)

**NOTE** Subsequent commands assume working in the chroot env, if not otherwise said.

- [Portage ebuild repo](https://github.com/dpopchev/Gentoo/wiki/Installing-the-Gentoo-base-system#Portage-ebuild-repository)
- [Get some software](https://github.com/dpopchev/Gentoo/wiki/Installing-the-Gentoo-base-system#Get-some-software)

# [Localization](https://github.com/dpopchev/Gentoo/wiki/Localization)

- [Timezone](https://github.com/dpopchev/Gentoo/wiki/Localization#Timmezone)
- [Locales](https://github.com/dpopchev/Gentoo/wiki/Localization#Locales)

# [Portage config](https://github.com/dpopchev/Gentoo/wiki/Portage-config)

### make.conf
- [ACCEPT_KEYWORDS](https://github.com/dpopchev/Gentoo/wiki/Accept-keywords)
- [ACCEPT_LICENSE](https://github.com/dpopchev/Gentoo/wiki/Accept-license)
- [GCC optimization flags](https://github.com/dpopchev/Gentoo/wiki/GCC--optimization-flags)
- [CPU_FLAGS_X86](https://github.com/dpopchev/Gentoo/wiki/CPU-feature-flags)
- [FEATURES](https://github.com/dpopchev/Gentoo/wiki/Portage-features)
- [EMERGE_DEFAULT_OPTS](https://github.com/dpopchev/Gentoo/wiki/Emerge-default-options)
- [MAKEOPTS](https://github.com/dpopchev/Gentoo/wiki/Makeopts)
- [GRUB_PLATFORMS](https://github.com/dpopchev/Gentoo/wiki/GRUB_PLATFORMS)
- [GENTOO_MIRRORS](https://github.com/dpopchev/Gentoo/wiki/Mirrors)
- [USE](https://github.com/dpopchev/Gentoo/wiki/Use)

### [Profile](https://github.com/dpopchev/Gentoo/wiki/Profile)

### [Per package USE flag control](https://github.com/dpopchev/Gentoo/wiki/Per-package-USE-flag-control)

### [General tools](https://github.com/dpopchev/Gentoo/wiki/General-tools)

### [Package sets](https://github.com/dpopchev/Gentoo/wiki/Package-sets)

### [Update world set](https://github.com/dpopchev/Gentoo/wiki/Update-world)

## Kernel config

### [Getting started](https://github.com/dpopchev/Gentoo/wiki/Getting-started)
### [Hardware detection](https://github.com/dpopchev/Gentoo/wiki/Hardware-detection-tools)
### [Live CD module look up](https://github.com/dpopchev/Gentoo/wiki/Live-CD-loaded-modules-look-up)
### [Menuconfig navigation](https://github.com/dpopchev/Gentoo/wiki/Menuconfig-navigation)
### [Minimum required options](https://github.com/dpopchev/Gentoo/wiki/Required-options)
### [USB support](https://github.com/dpopchev/Gentoo/wiki/USB-support)
### [Multiprocessors](https://github.com/dpopchev/Gentoo/wiki/Multiprocessors)
### [Microcode](https://github.com/dpopchev/Gentoo/wiki/Microcode)
### [Sound](https://github.com/dpopchev/Gentoo/wiki/ALSA)
### [Bluetooth](https://github.com/dpopchev/Gentoo/wiki/Bluetooth)

### [Compile and install](https://github.com/dpopchev/Gentoo/wiki/Compile-and-install)

## Configure the system

### [fstab](https://github.com/dpopchev/Gentoo/wiki/fstab)
### [Host and domain](https://github.com/dpopchev/Gentoo/wiki/Host-and-domain-information)
### [Network management](https://github.com/dpopchev/Gentoo/wiki/Network-management)
### [rc.conf](https://github.com/dpopchev/Gentoo/wiki/rc.conf)
### [System time](https://github.com/dpopchev/Gentoo/wiki/System-time)
### [System logger](https://github.com/dpopchev/Gentoo/wiki/System-logger)
### [Cron](https://github.com/dpopchev/Gentoo/wiki/Cron)
### [Users](https://github.com/dpopchev/Gentoo/wiki/Users)
