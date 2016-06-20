# Overview

Soletta™ Project is a framework for making IoT devices. With Soletta
Project's libraries, developers can easily write software for devices
that control actuators/sensors and communicate using standard
technologies. It enables adding smartness even on the smallest edge
devices.

Portable and scalable, it abstracts details of hardware and OS,
enabling developers to reuse their code and knowledge on different
targets.

Currently it supports [Linux](https://www.kernel.org/) (specially the [Ostro™ Project](https://ostroproject.org/)), [Zephyr™ Project](https://www.zephyrproject.org/), [RIOT](http://www.riot-os.org/) and [Contiki](http://www.contiki-os.org/). For a comprehensive list of supported boards and features please check the [[Supported OSes and Boards]] page.

More details about the project can be found on
[README](https://github.com/solettaproject/soletta/blob/master/README.md)

# Try it now!

In order to get you started with Soletta check the [[Quickstart]] page.

If you happen to have a board supported by our Yocto
[meta-soletta](https://github.com/solettaproject/meta-soletta) (Intel
MinnowBoard MAX or Intel Edison, we need help to have more board
images, such as BeagleBone and Raspberry Pi), then check our
[pre-built images](https://github.com/solettaproject/meta-soletta/releases).

They come with a web-based IDE that allows you to easily try Soletta,
the
[Soletta Development Application](https://github.com/solettaproject/soletta-dev-app/)!
No extra tools required, just boot that image in your board, plug it
to a network with DHCP, find the board using Avahi/Zeroconf and reach
its web-IDE. Then you can edit your FBP (Flow-Based Programs) and run
them right in that board! We even ship with a couple of samples to get
you going.


# Community
 * IRC: #soletta (freenode) - [web client](https://webchat.freenode.net/) - [log](http://irclog.whitequark.org/soletta) - [log archive](http://irclog.whitequark.org/soletta/index/)
 * [Mail lists](http://lists.solettaproject.org) - [Dev list archive](https://lists.solettaproject.org/pipermail/soletta-dev/)
 * [Twitter](https://twitter.com/solettaproject)
 * [Youtube Channel](https://www.youtube.com/channel/UCZHYr_2XdLzaEVUT1F5aMHw)


# Starting

See [[Quickstart]]

# Contributing

See [[Contributing]]

## Porting to other OSes

See [[Porting]]

# Documentation

* [[Documentation]] - This page has a more comprehensive list of Soletta project's documentation (i.e C API, flows etc).
* [[Samples]]

See also the [[Presentations]] page.

# Repositories

Soletta Project has some components, provided by different repositories:
 * Soletta - [repo](https://github.com/solettaproject/soletta)
 * Soletta Visual Editor - [repo](https://github.com/solettaproject/soletta-visual-editor)
 * Soletta Development Application - [repo](https://github.com/solettaproject/soletta-dev-app)
 * [[Soletta Machine Learning]] - [repo](https://github.com/solettaproject/soletta-machine-learning) - [[Soletta Machine Learning: Light Sensor Tutorial]]

[Full list](https://github.com/solettaproject)

# Packages

See [[Packages]]
