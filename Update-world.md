[Handbook](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Base#Updating_the_.40world_set)

Better update world set after setting profile.

Play with `euse` or others to fine tune default USE flags and similar, e.g.

```bash
euse -D gnome kde plasma # drop support for main DE if they will not be used
```

```bash
emerge --ask --verbose --update --deep --newuse @world
```