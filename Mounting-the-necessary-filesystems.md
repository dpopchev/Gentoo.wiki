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