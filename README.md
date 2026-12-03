Ultimarc-linux
==============

Library and command line utility

#### Introduction:
This utility will configure the following Ultimarc boards; ServoStik, PACDrive, IPAC Ultimate, I-Pac 2, I-Pac 4, Mini-Pac, JPAC, UltraStik 360, PacLED64, U-HID and U-HID Nano.  There is support for the PAC 2015 boards, UltraStik 2015 board and the previous generation of the PAC boards.  It uses json configuration files to configure the different boards.  It also supports the ability to change the device ID of the UltraStik 360 boards.  Allowing for the configuring of four different boards at once.

This library and command line utility support 2012 through 2015 boards.  If you need support for older Ultimarc boards, please look at the following utility developed by Travis, <a href='http://www.zumbrovalley.net/articles.php?catid=3'>Ipacutil</a> or use the Windows WinIpac v1 from <a href='http://www.ultimarc.com'>Ultimarc</a>

#### 2013-era I-PAC 2 (USB d209:0301 / d209:0311)
These boards (PS/2-style socket with USB via the Ultimarc cable, programmed by WinIPAC 2.00) use a
vendor control-transfer protocol instead of the HID reports used by other pre-2015 boards. Use a
normal pre-2015 I-PAC 2 configuration (`"version": 1`, `"product": "ipac2"`); umtool detects the
board and switches protocol automatically. The board must be connected by USB to program it.

* Example: src/umtool/ipac2_2013_d209_0301_example.json
* Preview the 96-byte payload without writing: `UMTOOL_DRYRUN=1 ./umtool config.json`
* Protocol and payload layout are documented in src/libs/ipac.c (`writeIPAC2013USB`).

#### Required Libraries
To build this tool the following libraries need to be install on your system.
* autoreconf
* automake
* libudev-dev
* json-c (0.11), <a href='https://github.com/json-c/json-c/wiki'>site</a>
* libusb-1.0 (1.0.18), <a href='http://libusb.info'>site</a>
* libtool

#### UDEV Rule:
This utility requires folder permission changes to the usb device directories before it can do the configuration changes to the boards.  The udev rule in the base directory named 21-ultimarc.rules needs to be placed in /etc/udev/rules.d directory.  Placing the file in that directory usually requires root permissions.

#### Building Utility:
To build this project, at the base directory run the following commands
* ./autogen.sh
* ./configure --disable-shared
* make

If you need extra debug statements for the IPac boards then run the following
* ./configure CFLAGS='-DDEBUG'
* make

If you need libraries for your own programs then configure with shared enabled
* ./configure --enable-shared
* make

The executable will be in src/umtool directory and named umtool.
* ./umtool ipac2.json

UMTool may also be installed system wide (Tested on Debian 11 Bullseye)
* sudo make install

Update your shared libraries if using --enable-shared when compiling
* sudo /sbin/ldconfig -v

#### Donations:
<a href='https://paypal.me/snowywhitewater?locale.x=en_US'>Click here to lend your support through PayPal!</a>
