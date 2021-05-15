- [Handbook](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/System#Configuring_the_network)
- [Gentoo wiki](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Networking)
- [netifrc](https://wiki.gentoo.org/wiki/Netifrc)

```bash
emerge --ask --noreplace net-misc/netifrc
```

DHCP should be default, but if other options need to be set see above resources:
**# Note:** DHCP is the default behavior if /etc/conf.d/net is empty or missing
```bash
cat /etc/conf.d/net
No such file or directory
```

```bash
cat /etc/hosts # if you any host info
```