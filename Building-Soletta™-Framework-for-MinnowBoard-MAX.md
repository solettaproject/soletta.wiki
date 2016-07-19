This page is intended to provide instructions about how to build and run Soletta™ Framework on the MinnowBoard MAX.

If instead you prefer to just use a pre-built image, please check [this page](https://github.com/solettaproject/soletta/wiki/Installing-Minnowboard-MAX-pre-built-image).

##Pre-requisites

 * python3 and python3-jsonschema installed in the host machine.
 * Familiarity with [Yocto](http://www.yoctoproject.org/docs/2.0.1/yocto-project-qs/yocto-project-qs.html) and [BitBake](http://www.yoctoproject.org/docs/2.0.1/bitbake-user-manual/bitbake-user-manual.html)
 * This guide uses **~/yocto** as the path to poky and other layers. If you put them anywhere else, adjust the instructions accordingly
 * Create a directory to place yocto subdirs, e.g.:
    `mkdir ~/yocto`

#### [Poky](https://www.yoctoproject.org/downloads) (Yocto's reference distro):

    cd ~/yocto
    git clone git://git.yoctoproject.org/poky

#### [Intel layer](https://www.yoctoproject.org/downloads/bsps/jethro20/intel-core2-32): 
    
    cd ~/yocto
    git clone git://git.yoctoproject.org/meta-intel

#### [Intel IoT Middleware layer](http://git.yoctoproject.org/cgit/cgit.cgi/meta-intel-iot-middleware):

    cd ~/yocto
    git clone git://git.yoctoproject.org/meta-intel-iot-middleware

#### [Soletta layer](http://github.com/solettaproject/meta-soletta):

    cd ~/yocto
    git clone git://github.com/solettaproject/meta-soletta.git

##Image generation
 
####Load the environment:

    cd ~/yocto/poky
    source oe-init-build-env

####Add the layers to bblayers:

    cd ~/yocto/poky/build
    echo 'BBLAYERS += "~/yocto/meta-intel"' >> conf/bblayers.conf
    echo 'BBLAYERS += "~/yocto/meta-soletta"' >> conf/bblayers.conf
    echo 'BBLAYERS += "~/yocto/meta-intel-iot-middleware"' >> conf/bblayers.conf

####Set the specific machine:

    echo 'MACHINE = "intel-corei7-64"' >> conf/local.conf

####For building without x11:

    echo 'DISTRO_FEATURES_remove = "x11"' >> conf/local.conf

####SmallOS

Use the smallos distro definition, part of meta-soletta:

    echo 'DISTRO = "smallos"' >> conf/local.conf

####Build
With the configuration part done, it's time to start the build. Beware the first build takes a *long* time:

    bitbake soletta-image

###Create bootable USB/SDCard:

With root permissions, run:

    ~/yocto/poky/scripts/contrib/mkefidisk.sh /dev/<target_device> ~/yocto/poky/build/tmp/deploy/images/intel-corei7-64/soletta-image-intel-corei7-64.hddimg /dev/<device_on_target>

 * **target_device** - the device name used by your host/build system. Usually /dev/sd[b-d] for USB stick and /dev/mmcblk0 for SD card.

 * **device_on_target** - it's the device the target will see. Usually /dev/sda for USB stick and /dev/mmcblk0 for SD card.

###Boot

By default, MinnowBoard boots to an [EFI shell](http://wiki.minnowboard.org/UEFI). If this happens, run the following command:

        bootx64

Luckily, it is possible to change this, so the board boots the sd-card / USB stick. Do the following:

  - Press **F2** during the boot, to open the Setup.
  - *Boot Maintenance Manager* → *Boot Options* → *Change Boot Order*
  - Press Enter to popup the list
  - Highlight *EFI Hard Drive* and use the `+` key to move it to the top of the list.
  - Press Enter and select *Commit Changes and Exit*
  - Press Esc, select *Reset System* and press Enter

Check [this article about UEFI shell](https://software.intel.com/en-us/articles/uefi-shell) if you're looking for more information about it.