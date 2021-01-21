## How are photos downloaded?
On startup and half hour, photOS synchronizes photos from WebDAV with a local folder (i.e. download new photos and delete photos not available anymore) . Thus, photOS can also show photos while the network is down.

## How do I configure the system?
photOS does not have a nice configuration user interface (yet). Read on if you want to changes things manually...

### How do I change the delay of the slideshow?
_ssh_ into your device, remount the root partition read/write, edit `DELAY` variable within `/usr/bin/photoframe.sh` and restart the script:

    > ssh root@photos-xxxxxxxx
    > mount -o remount,rw /
    > vi /usr/bin/photoframe.sh
    > /etc/init.d/S80photoframe restart

Please consider, that the time zone is set to UTC. Thus, you have to subtract or add hours to fit your timezone.

**Note**: These changes are overwritten on the next software update!

### How do I change the schedule of switching the monitor on and off?
_ssh_ into your device, remount the root partition read/write, edit the corresponding [rules](https://crontab.guru/) within `/etc/crontabs/root` and restart cron daemon:

    > ssh root@photos-xxxxxxxx
    > mount -o remount,rw /
    > vi /etc/crontabs/root
    > /etc/init.d/S51crond restart

**Note**: These changes are overwritten on the next software update!

