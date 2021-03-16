photOS snychronizes images from a WebDAV server. Although any standard compliant server should work, this page explains a setup using [Nextcloud](https://docs.nextcloud.com/server/19/user_manual/files/access_webdav.html).
With Nextcloud and the corresponding smartphone app it is possible to send photos directly from your smartphone to your photo frame. In addition, it is very simple to give other Nextcloud users permissions to also add images to your photo frame.

It is advised to create a separate Nextcloud user (e.g. _photoframe_), as the password needs to be stored in cleartext on that device and gives access to all data on that account. As user _photoframe_ create a folder "photos" and share the folder with your main Nextcloud account and additional accounts or gropus (family, friends, flatmates, ...). All those accounts can now share images with your photo frame.

The WebDAV URL needed for configuring photOS is typically something like htt<span>ps</span>://your.nextcloud<b>/remote.php/dav/files/</b>photoframe/photos.
