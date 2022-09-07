Depending on your needs, photOS can also be configured to show the images in portrait mode.

The following commands are executed on the device, so login into it:

    > ssh root@photos-xxxxxxxx
    > mount -o remount,rw /boot

Find the corresponding rotation in the [official Raspberry Pi documentation](https://www.raspberrypi.org/documentation/configuration/config-txt/video.md) and add it to _/boot/config.txt_ (e.g. 90 degree clockwise):

    .
    .
    .
    display_hdmi_rotate=1

Thereafter, reboot the device:

    > reboot

_config.txt_ is located on the first partition, if you want to change it directly on the SD-Card with your computer.
