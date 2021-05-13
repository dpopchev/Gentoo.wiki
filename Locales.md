- [Handbook](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Base#Configure_locales)
- [Gentoo wiki](https://wiki.gentoo.org/wiki/Localization/Guide#LINGUAS)

See supported locales
```bash
less  /usr/share/i18n/SUPPORTED
```

Add target locales
```bash
grep -iP 'en_US|bg_BG' /usr/share/i18n/SUPPORTED >> /etc/locale.gen
```

Generate
```bash
locale-gen
```

Select
```bash
eselect locale list
eselect locale set 4
eselect locale show
env-update
source /etc/profile
export PS1="(chroot) ${PS1}
```

Use `L10N` in to specify extra localization support, commonly used for downloads of additional language packs by packages. [Gentoo wiki](https://wiki.gentoo.org/wiki/Localization/Guide#L10N)
