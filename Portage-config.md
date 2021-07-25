# Previous step

[Localization](https://github.com/dpopchev/Gentoo/wiki/Localization)

# Resources

## Remote 
- [Handbook](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Stage#Configuring_compile_options)
- [Gentoo wiki](https://wiki.gentoo.org/wiki//etc/portage/make.conf)
- [Gentoo dev manual](https://devmanual.gentoo.org/eclass-reference/make.conf/index.html)
- [man](https://dev.gentoo.org/~zmedico/portage/doc/man/make.conf.5.html)
- [ebuild](https://devmanual.gentoo.org/eclass-reference/ebuild/index.html)
- [use flag index](https://www.gentoo.org/support/use-flags/)

## Local

### make.conf
```bash
less /usr/share/portage/config/make.conf.example
```

### man
```bash
man make.conf
```

# make.conf

## ACCEPT_KEYWORDS

Stable packages
```bash
grep -Pi accept_keywords /etc/portage/make.conf
ACCEPT_KEYWORDS="amd64"
# stable packages
# ~amb64 would allow bleeding edge of them all
```

Resources:
- [Gentoo wiki](https://wiki.gentoo.org/wiki/ACCEPT_KEYWORDS)
- [Gentoo knowledge base](https://wiki.gentoo.org/wiki/Knowledge_Base:Accepting_a_keyword_for_all_packages)

## ACCEPT_LICENSE

```bash
grep -Pi accept_license /etc/portage/make.conf
ACCEPT_LICENSE="-* @FREE"
```

Resources:
- [Handbook](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Base#Optional:_Configuring_the_ACCEPT_LICENSE_variable)
- [Gentoo wiki](https://wiki.gentoo.org/wiki//etc/portage/make.conf#ACCEPT_LICENSE)

## GCC optimization flags

```bash
grep -iP flags /etc/portage/make.conf
COMMON_FLAGS="-O2"
COMMON_FLAGS="${COMMON_FLAGS} -pipe"
COMMON_FLAGS="${COMMON_FLAGS} -march=native"
CFLAGS="${COMMON_FLAGS}"
CXXFLAGS="${COMMON_FLAGS}"
FCFLAGS="${COMMON_FLAGS}"
FFLAGS="${COMMON_FLAGS}"
```

Resources:
- [Handbook](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Stage#CFLAGS_and_CXXFLAGS)
- [Gentoo gcc optimization wiki](https://wiki.gentoo.org/wiki/GCC_optimization)
- [Gentoo safe cflags wiki](https://wiki.gentoo.org/wiki/Safe_CFLAGS)

### O2

[Source](https://wiki.gentoo.org/wiki/GCC_optimization#-O)  

`-O2` controls the overall level of optimization, `-O2` is *recommended* level of optimization unless the system has special needs

### pipe

[Source](https://wiki.gentoo.org/wiki/GCC_optimization#-pipe)

Increase compilation process by telling the compiler to use pipes instead of temporary files 
  
### march=native

[Source](https://wiki.gentoo.org/wiki/Safe_CFLAGS#Automatic_CPU_detection_by_the_compiler)

Enables auto-detection of the CPU's architecture
  
Check what GCC "native" know about your CPU: 
```bash
gcc -v -E -x c /dev/null -o /dev/null -march=native 2>&1 | grep /cc1
```

## CPU feature flags

```bash
# get tool
emerge --ask --oneshot app-portage/cpuid2cpuflags
# rm if present
perl -ni -e 'print unless /^[[:blank:]]*CPU_FLAGS_X86/' /etc/portage/make.conf
# append detected flags                    
cpuid2cpuflags | perl -pe 's/(?<=[:]\ )([\w[:blank:]]+)/"$1"/; s/[:]/\ =/;' >> /etc/portage/make.conf 
```

Resources
- [Make conf wiki](https://wiki.gentoo.org/wiki//etc/portage/make.conf#CPU_FLAGS_X86)
- [Gentoo wiki](https://wiki.gentoo.org/wiki/CPU_FLAGS_X86)

The `CPU_FLAGS_X86` variable informs Portage about the CPU flags (features) permitted by the CPU

## Portage features

```bash
grep -P FEATURE /etc/make.conf
FEATURE="${FEATURE} candy"
FEATURE="${FEATURE} downgrade-backup"
FEATURE="${FEATURE} unmerge-backup"
```

[Source](https://devmanual.gentoo.org/eclass-reference/make.conf/index.html)

### candy

Enable a special progress indicator when emerge.

### downgrade-backup   

Create a backup of the installed version before it is unmerged (if a binary package of the same version does not already exist)

### unmerge-backup 

Create a backup of each package before it is unmerged (if a binary package of the same version does not already exist)
  
### buildpkg, buildsyspkg, binpkg-multi-instance

Maybe test those in future.

A [note](https://forums.gentoo.org/viewtopic-t-1075024-start-0.html) on build package emerge counterpart: enabling feature will prevent emerge **--ignore-default-opts** take effect.

## Emerge defaults

```bash
grep -P EMERGE_DEFAULT_OPTS /etc/make.conf
EMERGE_DEFAULT_OPTS="${EMERGE_DEFAULT_OPTS} --usepkg=y"
EMERGE_DEFAULT_OPTS="${EMERGE_DEFAULT_OPTS} --quiet=y"
EMERGE_DEFAULT_OPTS="${EMERGE_DEFAULT_OPTS} --verbose=y"
EMERGE_DEFAULT_OPTS="${EMERGE_DEFAULT_OPTS} --keep-going=y"
EMERGE_DEFAULT_OPTS="${EMERGE_DEFAULT_OPTS} --jobs=${NPROC} --load-average=${NPROC}"
```

Resources:
- [Gentoo wiki](https://wiki.gentoo.org/wiki/EMERGE_DEFAULT_OPTS)
- [man emerge](https://dev.gentoo.org/~zmedico/portage/doc/man/emerge.1.html)

### --usepkg=y

tells emerge to use binary packages (from $PKGDIR) if they are available

### --quiet=y

Results may vary, but the general outcome is a reduced or condensed output from portage's displays

### --verbose=y

Currently this flag causes emerge to print out GNU info errors, if any, and to show the USE flags that will be used for each package when pretending

### --keep-going=y

Continue as much as possible after an error. See also `--resume` and `--skipfirst`

### --jobs=${NPROC}, --load-average=${NPROC}

emerge runs NPROC jobs at a time and try to keep the load average of the system less than ${NPROC}

### --binpkg-changed-deps=y, --binpkg-respect-use=y

Tells emerge to ignore binary packages for which the corresponding ebuild dependencies have changed since the packages were built
Tells emerge to ignore binary packages if their USE flags don't match the current configuration.
Consider to test in feature (consider it will block the default `--autounmask-use`)

## Makeopts

```
grep -P MAKEOPTS /etc/make.conf
MAKEOPTS="--jobs=${NPROC} --load-average=${NPROC}"
```

Resources:
- [Handbook](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Stage#MAKEOPTS)
- [Gentoo wiki](https://wiki.gentoo.org/wiki/MAKEOPTS)
- [Optimal value makeopts](https://blogs.gentoo.org/ago/2013/01/14/makeopts-jcore-1-is-not-the-best-optimization/)
- [Optimal value makeopts and emerge paralllels](https://www.preney.ca/paul/archives/341)

### --jobs=${NPROC} --load-average=${NPROC}

Defines parallel build, defines how many parallel compilations should occur when installing a package.

## GRUB_PLATFORMS

[Source](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Bootloader)

```bash
echo 'GRUB_PLATFORMS="efi-64"' >> /etc/portage/make.conf
```

## GENTOO_MIRRORS

Resources:
- [Handbook](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Base#Optional:_Selecting_mirrors)
- [Gentoo wiki](https://wiki.gentoo.org/wiki/Mirrorselect#Select_the_Gentoo_source_mirror.28s.29)

```bash
emerge --oneshot mirrorselect
mirrorselect -s5 -b100 -D # find top 5 fastes
```
## Use

Resources:
- [Handbook](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Base#Configuring_the_USE_variable)
- [use flag index](https://www.gentoo.org/support/use-flags/)
- [use flag dev manual](https://dev.gentoo.org/~gokturk/devmanual/head/general-concepts/use-flags/index.html)

### Per package control

Since `emerge` option --autounmask-write writes autounmask features into the corresponding config files. If the corresponding package.* is a directory, changes are written to the lexicographically last file in this directory.[source](https://wiki.gentoo.org/wiki/Knowledge_Base:Autounmask-write)

```bash
for d in /etc/portage/package.*; do touch $d/zzz_autounmask; done
```

Resources:
- [Gentoo wiki](https://wiki.gentoo.org/wiki//etc/portage/package.use)
- [Gentoo wiki USE](https://wiki.gentoo.org/wiki/Handbook:Parts/Working/USE#Declaring_USE_flags_for_individual_packages)

FAQ
- [Cleaning package.* from unused entries](https://wiki.gentoo.org/wiki/User:Tillschaefer/cleanup_package)
- [Find obsolete USE flags in package.use](https://forums.gentoo.org/viewtopic-t-897206-start-11.html)

# Profile

```bash
eselect profile list
eselect profile set 5 # generic desktop
eselect profile show
```

Resources:
- [Handbook](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Base#Choosing_the_right_profile)
- [Gentoo wiki](https://wiki.gentoo.org/wiki/Profile_(Portage))

A profile is a building block for any Gentoo system. Not only does it specify default values for USE, CFLAGS, and other important variables, it also locks the system to a certain range of package versions

# Package sets

```bash
emerge --list-sets
```

[Source](https://wiki.gentoo.org/wiki/Package_sets)

# Update world

Play with `euse` or others to fine tune default USE flags and similar, e.g.
```bash
# drop support for main DE if they will not be used
euse -D gnome kde plasma xfce 
```

```bash
emerge --ask --verbose --update --deep --newuse @world
```

Better update world set after setting profile.
[Source](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Base#Updating_the_.40world_set)