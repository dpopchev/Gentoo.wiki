# Previous step

[Preparing the disks](https://github.com/dpopchev/Gentoo/wiki/Preparing-the-disks)

# Resources 

[Handbook](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Stage)

# Update date and time

[Handbook](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Stage#Setting_the_date_and_time)

If the live medium is somehow off.

## Manual
```bash
date 100313162016
```

## Automatic

```bash
# Assumes Gentoo Live CD
ntpd -q -g
```

# Download tarball

Stage 3 tarball can be found:
- [Handbook](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Stage#Choosing_a_stage_tarball)
- [stage3 for amd64, openrc, multilib](https://bouncer.gentoo.org/fetch/root/all/releases/amd64/autobuilds/20210509T214503Z/stage3-amd64-20210509T214503Z.tar.xz)
- [mirrors](https://www.gentoo.org/downloads/mirrors/)

```bash
wget ${TARBALL_LINK}
```

[Verify and validate](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Stage#Verifying_and_validating)

# Unpack tarball

[Handbook](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Stage#Unpacking_the_stage_tarball)

## Gentoo live cd
```bash
tar xpvf stage3-*.tar.xz --xattrs-include='*.*' --numeric-owner -C /mnt/gentoo 
```

## non-Gentoo live cd

[Soruce](https://wiki.gentoo.org/wiki/Installation_alternatives#Installation_instructions)

```bash
tar --numeric-owner --xattrs -xvJpf stage3-*.tar.xz -C /mnt/gentoo 
```

# Next step

[Installing the Gentoo base system](https://github.com/dpopchev/Gentoo/wiki/Installing-the-Gentoo-base-system)