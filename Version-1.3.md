## Download

[knowledgeroot-1.3](http://download.knowledgeroot.org/knowledgeroot-1.3.tar.gz)

## Changelog

* new bootstrap styles for
  * create root page
  * new/edit page
  * new/edit content
* replaced prototypejs parts with jquery
* optimize tree for opera/chrome
* removed content details from content title
* removed unused code parts
* optimize css style

## Installation

* Download Knowledgeroot
* Unpack the Knowledgeroot package
* Put the Knowledgeroot folder to your webspace
* Start the Knowledgeroot install script with your browser: ​http://your.location/install.php
* Enter all required informations and press install
* After install check that the install.php and update.php are deleted 

## Notes

* you can open the frontend with your browser: ​http://your.location/
* you can open the admin interface with your browser: ​http://your.location/admin/
* With the admin interface you can install extensions and configure knowledgeroot
* the default login to frontend is user admin and password admin
* SECURITY INFORMATION: install the extension libsecure to protect your installation against XSS attacks 

## Upgrade
### Upgrade from 1.0.X / 1.1 / 1.2

* Make a backup of your data
* Keep in mind what extra extensions you have installed!
* Replace all files with the files in the archiv
* Copy your existing configs from the conf folder to the new installation
* Copy your extra extensions from system/extension/ to the new installation
* Copy your existing upload folder to the new installation
* Do not run update.php
* Delete install.php and update.php 

### Upgrade from 1.0.0rcX

* Make a backup of your data
* Keep in mind what extra extensions you have installed!
* Replace all files with the files in the archiv
* Copy your existing configs from the conf folder to the new installation
* Copy your extra extensions from system/extension/ to the new installation
* Copy your existing upload folder to the new installation
* Do not run update.php
* Delete install.php and update.php
* ADD COLUMN createdate to table content - see sql dumps for details
* ADD COLUMN defaultcontentposition to table tree - see sql dumps for details 

### Upgrade from 0.9.9.x

* Make a backup of your data
* Keep in mind what extra extensions you have installed!
* Replace all files with the files in the archiv
* Copy your existing configs from the conf folder to the new installation
* Copy your extra extensions from system/extension/ to the new installation
* Copy your existing upload folder to the new installation
* Open the following location with your browser and run update: ​http://your.location/update.php
* Delete install.php and update.php 

## Security

* enable libsecurity 

## Support
* [Bug Reports](https://github.com/lordlamer/knowledgeroot1/issues)
* [Forum](http://forum.linuxdelta.de)
* [Mailinglists](http://lists.knowledgeroot.org)