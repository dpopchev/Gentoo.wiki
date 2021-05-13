# Configuring the network 

[Handbook](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Networking)

Applicable if installation using minimal .

[Check for summary of methods](https://wiki.gentoo.org/wiki/Handbook:AMD64/Installation/Networking#Default:_Using_net-setup)

- Gentoo Live CD
  ```bash
  ip addr                     # see interface names
  net-setup ${NET_INTERFACE}  # try auto config
  ```