- [Handbook](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Base#Optional:_Selecting_mirrors)
- [Gentoo wiki](https://wiki.gentoo.org/wiki/Mirrorselect#Select_the_Gentoo_source_mirror.28s.29)

```bash
emerge --oneshot mirrorselect
mirrorselect -s5 -b100 -D # find top 5 fastes
```