## Main resources

[Handbook](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Base)

## Mounting the necessary filesystems

[Handbook](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Base#Mounting_the_necessary_filesystems)

`/proc`
- Gentoo Live CD
  ```bash
  mount --types proc /proc /mnt/gentoo/proc 
  ```
- [non Gentoo medium](https://wiki.gentoo.org/wiki/Installation_alternatives#Installation_instructions)
  ```bash
  mount -o bind /proc /mnt/gentoo/proc
  ```
  
`/sys`
```bash
mount --rbind /sys /mnt/gentoo/sys 
mount --make-rslave /mnt/gentoo/sys 
```

`/dev`
```bash
mount --rbind /dev /mnt/gentoo/dev 
mount --make-rslave /mnt/gentoo/dev 
```

`/dev/shm` for non Gentoo Live CD 
```bash
test -L /dev/shm && rm /dev/shm && mkdir /dev/shm 
mount --types tmpfs --options nosuid,nodev,noexec shm /dev/shm 
chmod 1777 /dev/shm
```

`/dev/shm` for Ubuntu live cd [note here](https://wiki.gentoo.org/wiki/Installation_alternatives#Installation_instructions) regarding [Python bug for broken `sem_open()`](https://bugs.gentoo.org/496328)
```bash
mount --rbind /run/shm /mnt/gentoo/run/shm
```

## Copy DNS info

[Handbook](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Base#Copy_DNS_info)

```bash
cp --dereference /etc/resolv.conf /mnt/gentoo/etc/
```

## Entering the new environment

[Handbook](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Base#Entering_the_new_environment)

- Gentoo Live CD
  ```bash
  chroot /mnt/gentoo /bin/bash 
  source /etc/profile 
  export PS1="(chroot) ${PS1}"
  ```
- [non Gentoo Live CD](https://wiki.gentoo.org/wiki/Installation_alternatives#Installation_instructions)
  ```bash
  chroot /mnt/gentoo /bin/env -i TERM=$TERM /bin/bash 
  env-update 
  source /etc/profile 
  export PS1="(chroot) $PS1" 
  ```

[Mounting partitions to end points](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Base#Mounting_the_boot_partition)
```bash
mount /dev/sda1 /boot
```

**NOTE** Subsequent commands assume working in the chroot env, if not otherwise said.

## Configuring Portage

[Handbook](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Base#Configuring_Portage)

### Ebuild repository

[Handbook](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Base#Gentoo_ebuild_repository)
```bash
mkdir --parents /etc/portage/repos.conf
cp /usr/share/portage/config/repos.conf /etc/portage/repos.conf/gentoo.conf
```

### Installing and updating a Gentoo ebuild repository snapshot 

[Handbook](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Base#Installing_a_Gentoo_ebuild_repository_snapshot_from_the_web)
```bash
emerge-webrsync
emerge --sync --quiet
```

### Get faouvorite editor

```bash
emerge -av vim
```