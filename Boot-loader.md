- [Handbook](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Bootloader)
- [Gentoo wiki](https://wiki.gentoo.org/wiki/GRUB2#UEFI_with_GPT)

```bash
grep GRUB_PLATFORMS /etc/portage/make.conf
# expect efi-64
emerge -a grub
grub-install --target=x86_64-efi --efi-directory=/boot
grub-mkconfig -o /boot/grub/grub.cfg
```