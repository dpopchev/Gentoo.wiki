# Previous step

[Installing the Gentoo base system](https://github.com/dpopchev/Gentoo/wiki/Installing-the-Gentoo-base-system)

# Timezone

[Source](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Base#Timezone)

OpenRC:
```bash
ls /usr/share/zoneinfo
echo "Europe/Sofia" > /etc/timezone
emerge --config sys-libs/timezone-data
```

# Locales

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

Select default locale
```bash
eselect locale list
eselect locale set ${YOUR_CHOICE}
env-update
source /etc/profile
export PS1="(chroot) ${PS1}
```

Use `L10N` in to specify extra localization support, commonly used for downloads of additional language packs by packages. [Gentoo wiki](https://wiki.gentoo.org/wiki/Localization/Guide#L10N)

# Next step

[Portage config](https://github.com/dpopchev/Gentoo/wiki/Portage-config)