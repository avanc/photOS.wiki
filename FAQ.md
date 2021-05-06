## How are photos downloaded?
On startup and every half hour, photOS synchronizes photos from WebDAV to a local folder (i.e. download new photos and delete photos not available anymore). Thus, photOS can also show photos while the network is down.

## What are the ssh credentials (username and password)?
The user is `root` with an empty password:

    > ssh root@photos-xxxxxxxx


## How do I configure the system?
Network configuration (e.g. WiFi) has to be done directly on the SD-Card ([[Installation]]), most other options can be configured via the webui. Just type the IP of your photOS system into a browser in the same network.

Read on if you want to change configurations not (yet) available within the webui...

### How do I change network settings in a running system?
_ssh_ into your device, edit `/data/etc/wpa_supplicant.conf` for wireless connection and reboot the system:

    > ssh root@photos-xxxxxxxx
    > vi /data/etc/wpa_supplicant.conf
    > reboot

### How do I change the delay of the slideshow?
~~_ssh_ into your device, remount the root partition read/write, edit `DELAY` variable within `/usr/bin/photoframe.sh` and restart the script.~~

Starting with photOS 0.3.0, this can be done via the webui.

**Note**: If you changed the file by hand in the past, the old photoframe.sh is still active due to overlay fs _magic_. This will cause problems with photOS >= 0.3.0. and manual intervention is needed:

    > ssh root@photos-xxxxxxxx
    > rm /data/usr/bin/photoframe.sh
    > remount -o remount /usr


## I want the bleeding edge!
Great that you want to test new features and help development. Just follow the the instructions for [[activating pre-releases| Bleeding Edge]].
