# Configuring the network

Resources:

- [Handbook](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Networking)

## Setup interface

Applicable if installation using minimal Gentoo Live CD.

```bash
# see interface names
ip addr
# auto config should work fine
net-setup ${NET_INTERFACE}                 
```

[Check for summary of methods](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Networking#Default:_Using_net-setup)

## Next step

[Preparing the disks](https://github.com/dpopchev/Gentoo/wiki/Preparing-the-disks)