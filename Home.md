# Gentoo @ ODROID-C2

## A Little Introduction
What an ODROID-C2 is, should already be known, if you have reached this page.

Yay! Linux runs on ODROID-C2, so does Gentoo. Multimedia is a bit troublesome, although.

For simple headless operation, without accelerated graphics and fancy sound output, e.g. stand-alone server mode, everything runs perfectly (apart from accepting keywords from time to time).

If you for some reason want to build a media center on top of Gentoo, some work has to be done (and it is being done at the moment).

## make.conf

The most important settings are the CFLAGS/CXXFLAGS. This should suffice:

`CFLAGS="-march=armv8-a+crc -mtune=cortex-a53 -ftree-vectorize -O2 -pipe"`

ODROID-C2 has a quadcore cpu. Therefore MAKEOPTS can be as follows:

`MAKEOPTS="-j4"`

Please note: `-j4` may lead to `memory not available` errors during compilation. Most notably dev-libs/boost.

Any other settings in make.conf can be chosen according your taste

## Networking
Install dhcpcd by `emerge dhcpcd` and then add to /etc/conf.d/net:
`config_eth0="dhcp"`

Use the Linux kernel boot option: `net.ifnames=0`