[Handbook](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/System#Host_and_domain_information)

Name your computer
```bash
vim /etc/conf.d/hostname
```

If no domain name is configured, then users will notice they get "This is hostname.(none)" messages at their login screen. This should then be fixed by editing /etc/issue and deleting the string .\O from that file.
```bash
vim /etc/issue
```