# This document is deprecated!
Since July 2023 stuff related with preparing OC devel VM is moved to https://github.com/opencaching/deployment repository.

All request from below are already moved to opencaching/deployment repo and labeled with [Legacy VM request](https://github.com/opencaching/deployment/issues?q=is%3Aissue+is%3Aopen+label%3A%22Legacy+VM+request%22).

If you want to request for anything for a next release of a VM please create an issue in opencaching/deployment repo.

## The list of things to be added in future versions of the VM

** _A small note :)_ The release of a new version of the virtual machine is a little work. Therefore, this list may lie here really long time, until you REALLY need to do. **

----

The list of things added in previous versions can be found [here](vm_making_of).

## TODO (version unspecified)
   - enable ssl in VM
   - default samba config
   - Compare cronjobs with production nodes?.
   - Enable the display of errors in the php.ini?
   - MySQL database: add full data from the table nuts_layer?
   - Proper MySQL configuration to prevent errors like [this one](https://github.com/opencaching/opencaching-pl/issues/823)
   - up to date solutions for the following in both development and production environments :
   - documenting and executing mechanism to convert and import/update NATURA 2000 data directly from official source
   - documenting and executing mechanism to convert and import/update NUTS_LAYER data directly from official source
   - documenting and executing mechanism to convert and deploy resource files (ie attribute icons from SVG to PNG)
