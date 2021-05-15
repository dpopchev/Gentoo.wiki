- [Handbook](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/System#About_fstab)
- [Gentoo wiki](https://wiki.gentoo.org/wiki/Fstab)
- [EFI system partition](https://wiki.gentoo.org/wiki/EFI_System_Partition)
- [Partlabel vs Label])https://blog.redbranch.net/2018/05/17/labeling-partitions-with-label-and-partlabel/)

```bash
blkid
```

```bash
lsblk -o name,label,partlabel # see if label or partlabel is set
e2label /dev/sdo3 NEW_LABEL # set a label property
```

```bash
grep -P '^[[:blank:]]*[^#][\w[:blank:]=\/,]+\d[[:blank:]]\d$' /etc/fstab
```