- [Handbook](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Base#Optional:_Configuring_the_ACCEPT_LICENSE_variable)
- [Gentoo wiki](https://wiki.gentoo.org/wiki//etc/portage/make.conf#ACCEPT_LICENSE)

```bash
grep -Pi accept_license /etc/portage/make.conf
ACCEPT_LICENSE="-* @FREE"
```