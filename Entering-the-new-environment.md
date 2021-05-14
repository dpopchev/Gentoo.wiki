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

[Mounting partitions to mount points](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Base#Mounting_the_boot_partition)
```bash
mount /dev/sda1 /boot
```

**NOTE** Subsequent commands assume working in the chroot env, if not otherwise said.