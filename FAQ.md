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
_ssh_ into your device, remount the root partition read/write, edit `DELAY` variable within `/usr/bin/photoframe.sh` and restart the script:

    > ssh root@photos-xxxxxxxx
    > mount -o remount,rw /
    > vi /usr/bin/photoframe.sh
    > /etc/init.d/S80photoframe restart

**Note**: These changes are overwritten on the next software update!

## I want the bleeding edge!
Great that you want to test new features and help development. Just follow the the instructions for [[activating pre-releases| Bleeding Edge]].
