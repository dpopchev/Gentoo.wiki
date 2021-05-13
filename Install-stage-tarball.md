# Main resources

[Handbook](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Stage)

## Update date and time

[Handbook](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Stage#Setting_the_date_and_time)

If the live medium is somehow off.

- Manual
  ```bash
  date 100313162016
  ```
- Automatic, assumes Gentoo Live CD
  ```bash
  ntpd -q -g
  ```

## Download tarball

- [Handbook](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Stage#Choosing_a_stage_tarball)
- [stage3 for amd64, openrc, multilib](https://bouncer.gentoo.org/fetch/root/all/releases/amd64/autobuilds/20210509T214503Z/stage3-amd64-20210509T214503Z.tar.xz)
- [mirrors](https://www.gentoo.org/downloads/mirrors/)

```bash
wget ${LINK}
```

[Verify and validate](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Stage#Verifying_and_validating)

## Unpack tarball

[Handbook](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Stage#Setting_the_date_and_time)

- Gentoo live cd
  ```bash
  tar xpvf stage3-*.tar.xz --xattrs-include='*.*' --numeric-owner -C /mnt/gentoo 
  ```
- [non Gentoo medium](https://wiki.gentoo.org/wiki/Installation_alternatives#Installation_instructions)
  ```bash
  tar --numeric-owner --xattrs -xvJpf stage3-*.tar.xz -C /mnt/gentoo 
  ```