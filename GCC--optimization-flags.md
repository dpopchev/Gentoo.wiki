- [Handbook](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Stage#CFLAGS_and_CXXFLAGS)
- [Gentoo gcc optimization wiki](https://wiki.gentoo.org/wiki/GCC_optimization)
- [Gentoo safe cflags wiki](https://wiki.gentoo.org/wiki/Safe_CFLAGS)

Flags:
- [`-O2`](https://wiki.gentoo.org/wiki/GCC_optimization#-O)  
  
  `-O2` controls the overall level of optimization, `-O2` is *recommended* level of optimization unless the system has special needs

- [`-pipe`](https://wiki.gentoo.org/wiki/GCC_optimization#-pipe)
  
  Incraces compilation process by telling the compiler to use pipes instead of temporary files 
  
- [`-march=native`](https://wiki.gentoo.org/wiki/Safe_CFLAGS#Automatic_CPU_detection_by_the_compiler)

  Enables auto-detection of the CPU's architecture
  
  Check what GCC "native" know about your CPU: 
  ```bash
  gcc -v -E -x c /dev/null -o /dev/null -march=native 2>&1 | grep /cc1
  ```
  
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
