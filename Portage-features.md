[make conf wiki](https://devmanual.gentoo.org/eclass-reference/make.conf/index.html#index)

Features:
- `candy`

  Enable a special progress indicator when emerge.
  
- `downgrade-backup`

  Create a backup of the installed version before it is unmerged (if a binary package of the same version does not already exist)
  
- `unmerge-backup`

  Create a backup of each package before it is unmerged (if a binary package of the same version does not already exist)
  
```bash
grep -P FEATURE /etc/make.conf
FEATURE="${FEATURE} candy"
FEATURE="${FEATURE} downgrade-backup"
FEATURE="${FEATURE} unmerge-backup"
```

**NOTE:** 
- interesting to implement `buildpkg` or `buildsyspkg`
- [A note on build package emerge counterpart: enabling feature will prevent emerge **--ignore-default-opts** take effect](https://forums.gentoo.org/viewtopic-t-1075024-start-0.html)