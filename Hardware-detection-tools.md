[Hardware detection software](https://wiki.gentoo.org/wiki/Hardware_detection)

```bash
emerge -av lshw pciutils usbutils
```

```bash
lshw | grep -i driver | perl -pe 's/^.*driver=(\S+).*$/$1/g;' | sort -u
```