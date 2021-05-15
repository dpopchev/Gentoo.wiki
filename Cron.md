[Gentoo wiki](https://wiki.gentoo.org/wiki/Cron#cronie)

If `sysklogd` with `logrotate` is emerged at [System logger](https://github.com/dpopchev/Gentoo/wiki/System-logger), the already `cronie` is installed.

```bash
emerge -a cronie
rc-update add cronie default
```