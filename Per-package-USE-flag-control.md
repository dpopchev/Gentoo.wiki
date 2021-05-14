- [Gentoo wiki](https://wiki.gentoo.org/wiki//etc/portage/package.use)
- [Gentoo wiki USE](https://wiki.gentoo.org/wiki/Handbook:Parts/Working/USE#Declaring_USE_flags_for_individual_packages)

Since [`emerge` option --autounmask-write writes autounmask features into the corresponding config files. If the corresponding package.* is a directory, changes are written to the lexicographically last file in this directory.](https://wiki.gentoo.org/wiki/Knowledge_Base:Autounmask-write)

```bash
touch /etc/portage/package.use/zzzzzz-autounmask
touch /etc/portage/package.mask/zzzzzz-autounmask
```