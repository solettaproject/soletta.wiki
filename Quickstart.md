This guide contains information and steps to use and create applications
using the Soletta™ Framework.

Before starting, see the [[Build requirements]].

It is necessary to keep in mind that some of the requirements are optional and
it is possible to build Soletta without them, but some features will not be
available. For instance, it is possible to build Soletta without [libcurl]
(http://https://curl.haxx.se/) but HTTP client features will be disabled
(both node types and C API).

If you have one of the following development boards, you may just flash a
pre-built image and start to code directly in the board:
 * [Intel® Edison](https://github.com/solettaproject/soletta/wiki/Installing-Intel%C2%AE-Edison-pre-built-image)
 * [Intel® Galileo Gen2](https://github.com/solettaproject/soletta/wiki/Installing-Intel%C2%AE-Galileo-Gen2-pre-built-image)
 * [Minnowboard MAX](https://github.com/solettaproject/soletta/wiki/Installing-Minnowboard-max-pre-built-image)

### Download

  - Since Soletta uses **git submodules** the best way to get started is to clone the repository. So get a **git** client and clone the repository:

```sh
    $ git clone git@github.com:solettaproject/soletta.git
```

Or you may use a visual client

### Building

In order to have Soletta built and running, do:

```sh
$ cd soletta
$ make thirdparty-update
$ make alldefconfig
$ make -j
```

All the build options are available through the menuconfig rule (`$ make menuconfig`).
To see other options and targets, issue `$ make help`.

If one wants to test the samples:

```sh
$ make samples
```

This is for compiling on your current host machine. If you want to
cross-compile Soletta, please check:

* [[Compiling Soletta™ framework for Zephyr]]

#### Tips and tricks

The default install prefix is `/usr/` so one must have write permission to
that directory to be able to run `make install`. There are two different ways to
change the install directory: setting the `DESTDIR` environment variable (`$ make install
DESTDIR=/path/to/`) or through the ``menuconfig`` rule.

If the install directory is not the default one, it will probably be necessary to
set some environment variables properly:

```sh
$ export LD_LIBRARY_PATH=/path/to/lib/:$LD_LIBRARY_PATH
$ export PKG_CONFIG_PATH=/path/to/lib/pkgconfig:$PKG_CONFIG_PATH
```

In case of build failure, please check if the support to *DTLS* is disabled.
Currently the support to *DTLS* is not working and it should not be used. This
is the reason why it is disabled by default. If one accidentally has enabled
it, please turn this feature off.

```
$ make menuconfig
Network -> Enable DTLS (Datagram Transport Layer Security) support
```

### Playing with Soletta

There are two paths to create an application using Soletta, using its *C* API or
writing a flow based programming file. The samples directory contains small
applications for both cases. Please take a look at the `src/samples` folder.

Other resources are available in the wiki:

* [[Logic constructs on Soletta flows]] - Text to avoid pitfalls while doing flow base programming on Soletta
* [[HTTP on Soletta flows]] - Describes the available node types to deal with HTTP
* [[JSON on Soletta flows]] - How to use JSON on flows
* [[Strings on Soletta flows]] - Information about the general usage of strings over flows
* [Tutorial - Developing an application using Soletta](https://github.com/solettaproject/soletta/blob/master/doc/tutorials/ostro-oic-tutorial/step0/tutorial.md) - A step by step guide to write an application using Soletta

### Contributing

Please follow the steps described on [[Contributing]]
