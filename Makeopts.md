- [Handbook](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Stage#MAKEOPTS)
- [Gentoo wiki](https://wiki.gentoo.org/wiki/MAKEOPTS)
- [Optimal value makeopts](https://blogs.gentoo.org/ago/2013/01/14/makeopts-jcore-1-is-not-the-best-optimization/)
- [Optimal value makeopts and emerge paralllels](https://www.preney.ca/paul/archives/341)

Parallel build:
- `MAKEOPTS`

  defines how many parallel compilations should occur when installing a package
  
```
grep -P MAKEOPTS /etc/make.conf
MAKEOPTS="--jobs=${NPROC} --load-average=${NPROC}"
```
