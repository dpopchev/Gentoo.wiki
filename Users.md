[Handbook](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Finalizing#Adding_a_user_for_daily_use)

Root
```bash
passwd
```

Users
```bash
useradd -m -G users,wheel,audio -s /bin/bash dimitar
passwd dimitar
```