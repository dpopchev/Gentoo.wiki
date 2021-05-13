- [Make conf wiki](https://wiki.gentoo.org/wiki//etc/portage/make.conf#CPU_FLAGS_X86)
- [Gentoo wiki](https://wiki.gentoo.org/wiki/CPU_FLAGS_X86)

The `CPU_FLAGS_X86` variable informs Portage about the CPU flags (features) permitted by the CPU
```bash
emerge --ask --oneshot app-portage/cpuid2cpuflags
perl -ni -e 'print unless /^[[:blank:]]*CPU_FLAGS_X86/' /etc/portage/make.conf                        # rm if present
cpuid2cpuflags | perl -pe 's/(?<=[:]\ )([\w[:blank:]]+)/"$1"/; s/[:]/\ =/;' >> /etc/portage/make.conf # append detected flags
```