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