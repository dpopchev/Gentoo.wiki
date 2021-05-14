- [Gentoo wiki](https://wiki.gentoo.org/wiki//etc/portage/package.use)
- [Gentoo wiki USE](https://wiki.gentoo.org/wiki/Handbook:Parts/Working/USE#Declaring_USE_flags_for_individual_packages)

Since [`emerge` option --autounmask-write writes autounmask features into the corresponding config files. If the corresponding package.* is a directory, changes are written to the lexicographically last file in this directory.](https://wiki.gentoo.org/wiki/Knowledge_Base:Autounmask-write)

```bash
for d in /etc/portage/package.*; do touch $d/zzz_autounmask; done
```

FAQ
- [Cleaning package.* from unused entries](https://wiki.gentoo.org/wiki/User:Tillschaefer/cleanup_package)
- [Find obsolete USE flags in package.use](https://forums.gentoo.org/viewtopic-t-897206-start-11.html)