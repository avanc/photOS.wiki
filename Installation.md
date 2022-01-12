This page describes the installation of a prebuild image. If you want to compile an image by your own see [[Building an Image]].

1. Download the [latest stable release](https://github.com/avanc/photOS/releases/) for your device
2. Extract the image file from the archive
3. Write the image file to your SD card:

    **If you use Windows**, just follow [these instructions](http://www.raspberrypi.org/documentation/installation/installing-images/windows.md).

    **If you use Linux or OSX**, there's a [writeimage.sh](https://raw.githubusercontent.com/avanc/photos/master/writeimage.sh) script that will do everything for you, including the setup of a wireless network connection and configuration of the dav server credentials. Just run the script as follows (replacing the arguments with appropriate values):

        ./writeimage.sh -d /dev/mmcblk0 -i "/path/to/photos.img.xz" -n 'YOURSSID:YOURKEY' 

    **Note**: Specify the device path to the disk and not to some partition (e.g. `/dev/mmcblk0` instead of `/dev/mmcblk0p1`).

4. Configure photOS (not needed if image was written to SD card using _writeimage.sh_):

    1. Mount first partition (usually /dev/mmcblk0p1)
    
        **Note**: Partition should be automatically mounted on Windows when reinserting the SD card
    
    2. Create file _wpa_supplicant.conf_ and add your wifi credentials:
    
            update_config=1
            ctrl_interface=/var/run/wpa_supplicant
            network={
              scan_ssid=1
              ssid="YOURSSID"
              psk="YOURKEY"
            }
      See [[Wifi]] for additional details on Wifi configuration.

5. After first boot, photOS greets you with a placeholder image and points you to the URL of the webui, were the system can be [[configured|Configuration]] (e.g. WebDAV credentials and operation schedule).