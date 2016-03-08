## Quick start

This guide contains information and steps to use and create applications
using Soletta framework.

Before starting, see the build requirements:

  [[Build-requirements]]

It is necessary keep in mind that some requirements are optional and
it is possible to build without them, but some features will not be
available. For instance, it is possible build Soletta without [libcurl]
(http://https://curl.haxx.se/) but HTTP client features will be disabled,
it means node types and C api.

### Building

In order to have Soletta built and running:

```
make thirdparty-update
make alldefconfig
make -j
```

All the build options are available through the menuconfig (`make menuconfig`).
To see the other options and targets `make help`.

If one wants test the samples:

```
make samples
```

#### Tips and tricks

The default install prefix is `/usr/` so one must have write permission to
that directory to be able to run `make install`. There are two different ways to
change the install directory, giving the `DESTDIR` variable (`make install
DESTDIR=/path/to/`) or through the menuconfig.

If the install directory is not the default one, likely it will be necessary
set some environment variables properly:

```
export LD_LIBRARY_PATH=/path/to/lib/:$LD_LIBRARY_PATH
export PKG_CONFIG_PATH=/path/to/lib/pkgconfig:$PKG_CONFIG_PATH
```

In case of build failure, please check if the support to *DTLS* is disabled.
Currently the support to *DTLS* is not working and it should not be used. This
is the reason why it is disabled by default. If one accidentally has enabled
it, please turn this feature off.

```
make menuconfig
Network -> Enable DTLS (Datagram Transport Layer Security) support
```

### Playing with Soletta

There are two paths to create an application using Soletta, using *C* API or
writing a flow based programming file. The samples directory contains small
applications for both cases. Please take a look in the `src/samples` folder.

Other resources are available in the wiki:

* [[Logic-constructs-on-Soletta-flows]] - Introduction to flow base programming on Soletta
* [[HTTP-on-Soletta-flows]] - Describe the available node types to deal with HTTP
* [[JSON-on-Soletta-flows]] - How to use JSON on flows
* [[Strings-on-Soletta-flows]] - Information about the general usage of strings over flows

### Contributing

Please follow the steps described on [[Contributing]]
