- [Handbook](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/System#Init_and_boot_configuration)
- [Gentoo wiki](https://wiki.gentoo.org/wiki/System_time)
- [Network time protocol](https://wiki.gentoo.org/wiki/Network_Time_Protocol)

```bash
grep -P clock= /etc/conf.d/hwclock # check if set to UTC
```

[set system time via chrony](https://wiki.gentoo.org/wiki/Chrony)
```bash
emerge -a chrony
```

tell chronyd that the machine will be assumed to have gone offline when 2 requests have been sent to it without receiving a response. 

```bash
sed -i -nr 's/iburst$/& auto_offline/g; p;' /etc/chrony/chrony.conf
```

In such case re enable polling wiht
```bash
chronyc online
```

Use UTC:
```bash
sed -i -r '$a\\n# assume UTC\nrtconutc' /etc/chrony/chrony.conf
```

add service to default runlevel
```bash
rc-update chronyd start
rc-update add chronyd default
```