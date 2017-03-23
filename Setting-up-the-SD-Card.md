## Using our image:
After setting up the Odroid XU-4, we made an image which has a bunch of things already setup and installed, including ROS, opencv, and a clone of this github repository.

This image is saved as a `.gz` file (currently `funrobo_image.gz`, and it can be copied to the Odroid's emmc card using the following command:
```
gzip -dc <filepath to image.gz> | sudo dd bs=4M of=<filepath to emmc card>
```
For example, if I am in the directory with the image file and the emmc card is in `/dev/disk/by-id/mmc-SDW32G_0x99d850c0`, I would copy the image to the emmc card with the follwoing command:
```
gzip -dc funrobo_image.gz | sudo dd bs=4M of=/dev/disk/by-id/mmc-SDW32G_0x99d850c0
```

## Original Setup:
There were a couple of places we had to go to setup the Odroid:

* We used the most recent image [from here](http://east.us.odroid.in/ubuntu_14.04lts/) and have tested both the minimal and lubuntu images.

* Download the image you want and extract it using: `xz -d <image_file.xz>`
     note: I like to move the image file to another directory so I know where it is before I extract it.

* We followed these [raspberry pi instructions](https://www.raspberrypi.org/documentation/installation/installing-images/linux.md) to flash the SD card with the image. Just use the odroid image you downloaded in place of the raspian image in the instructions.
*    [these odroid instructions](http://odroid.us/mediawiki/index.php?title=Step-by-step_Ubuntu_SD_Card_Setup)         specifically reference the odroid, but they have some commands that weren’t working and are generally less clear.

* If you are having problems, make sure the card has the label you think it has. Every time I have flashed an SD card, it has been in `/dev/sdx` (where x is whatever the next letter is after your hard drives)

* After following these instructions, we had to edit the `boot.ini` file to set the resolution of the connected display before we could see the image (instructions for editing the file are in comments in the file)

* After flashing the SD card, insert it in the Odroid and power it up. If everything worked correctly, both the red power light and the blue status light will light up within a few seconds.
