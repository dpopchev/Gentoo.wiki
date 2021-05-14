[Handbook](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Kernel#Post-install.2Fupgrade_tasks)

```bash
cd /usr/src/linux 
make -j$(nproc) && make -j$(nproc) modules_install && make install
```