[Hardware detection software](https://wiki.gentoo.org/wiki/Hardware_detection)

```bash
emerge -av lshw pciutils usbutils
```

```bash
lshw | grep -i driver | perl -pe 's/^.*driver=(\S+).*$/$1/g;' | sort -u
```

[Try to match loaded module and kernel configs](https://unix.stackexchange.com/a/89545)
```bash
fgrep -r --include=Makefile ' usbcore.o' | grep -Po `CONFIG_\w+` | xargs -I{} grep -P "\b{}\b" .config
```