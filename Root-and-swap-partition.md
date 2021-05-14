[Handbook](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Disks#Activating_the_swap_partition)

Activate swap
```bash
swapon /dev/sda2    
```

Mount root partition
```bash
mkdir --parents /mnt/gentoo && mount /dev/sda3 /mnt/gentoo 
```