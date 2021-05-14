- [Handbook](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Base#Choosing_the_right_profile)
- [Gentoo wiki](https://wiki.gentoo.org/wiki/Profile_(Portage))

A profile is a building block for any Gentoo system. Not only does it specify default values for USE, CFLAGS, and other important variables, it also locks the system to a certain range of package versions

```bash
eselect profile list
eselect profile set 5 # generic desktop
eselect profile show
```