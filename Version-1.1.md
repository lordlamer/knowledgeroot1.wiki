Download

    ​knowledgeroot-1.0.4 from Linuxdelta
    ​knowledgeroot-1.0.4 from Sourceforge 

Changelog

    dojotoolkit upgrade to version 1.6.2
        this fixes problems with google chrome 29 
    zendframework upgrade to version 1.12.3
    prototype upgrade to version 1.7.1
    removed uploadImage from dojorte 

Installation

    Download Knowledgeroot
    Unpack the Knowledgeroot package
    Put the Knowledgeroot folder to your webspace
    Start the Knowledgeroot install script with your browser: ​http://your.location/install.php
    Enter all required informations and press install
    After install check that the install.php and update.php are deleted 

Notes

    you can open the frontend with your browser: ​http://your.location/
    you can open the admin interface with your browser: ​http://your.location/admin/
    With the admin interface you can install extensions and configure knowledgeroot
    the default login to frontend is user admin and password admin
    SECURITY INFORMATION: install the extension libsecure to protect your installation against XSS attacks 

Upgrade
Upgrade from 1.0.X

    Make a backup of your data
    Keep in mind what extra extensions you have installed!
    Replace all files with the files in the archiv
    Copy your existing configs from the conf folder to the new installation
    Copy your extra extensions from system/extension/ to the new installation
    Copy your existing upload folder to the new installation
    Do not run update.php
    Delete install.php and update.php 

Upgrade from 1.0.0rcX

    Make a backup of your data
    Keep in mind what extra extensions you have installed!
    Replace all files with the files in the archiv
    Copy your existing configs from the conf folder to the new installation
    Copy your extra extensions from system/extension/ to the new installation
    Copy your existing upload folder to the new installation
    Do not run update.php
    Delete install.php and update.php
    ADD COLUMN createdate to table content - see sql dumps for details
    ADD COLUMN defaultcontentposition to table tree - see sql dumps for details 

Upgrade from 0.9.9.x

    Make a backup of your data
    Keep in mind what extra extensions you have installed!
    Replace all files with the files in the archiv
    Copy your existing configs from the conf folder to the new installation
    Copy your extra extensions from system/extension/ to the new installation
    Copy your existing upload folder to the new installation
    Open the following location with your browser and run update: ​http://your.location/update.php
    Delete install.php and update.php 

Security

    enable libsecurity 

Extensions

    FCKeditor and Tinymce are available over extension repository 

Support

    Mailinglists ​http://lists.knowledgeroot.org
    Forum ​http://forum.linuxdelta.de 