- [Hadnbook](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Tools#System_logger)
- [Security handbook](https://wiki.gentoo.org/wiki/Security_Handbook/Logging)

- [sysklogd](https://wiki.gentoo.org/wiki/Sysklogd)
- [Logrotate](https://wiki.gentoo.org/wiki/Logrotate)
```bash
euse -E logrotate -p app-admin/sysklogd
emerge -a sysklogd
rc-update add sysklogd default
```