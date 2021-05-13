[Handbook](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Base#Timezone)

OpenRC:
```bash
ls /usr/share/zoneinfo
echo "Europe/Sofia" > /etc/timezone
emerge --config sys-libs/timezone-data
```