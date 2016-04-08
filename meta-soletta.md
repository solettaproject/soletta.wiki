The meta-soletta project is a meta-layer for [Yocto](https://www.yoctoproject.org/) that contains the needed recipes to cross-compile [Soletta](https://solettaproject.org/) and generate images for a target board.

The generated images are a snapshot of the operating system ready to be booted. It contains the necessary softwares for an easier IoT development.
 
#### Supported Boards

The project current supports the following boards:
  - Intel Edison
  - Minnowboard Max
  - Intel Galileo Gen2
  - BeagleBone Black
  - GigaByte GB-BXBT-3825

#### Generating the images

It's recommended to used [Ostro OS Project](https://ostroproject.org). Ostro OS is a Yocto based Operating System tailored for IoT  smart devices.

Follow this Ostro documentation to be able to it: [Ostro Project - Building Images] (https://ostroproject.org/documentation/howtos/building-images.html)

#### Installing the images

To install the generated image follow this tutorial from Ostro: [Booting and Installation](https://ostroproject.org/documentation/howtos/booting-and-installation.html)

