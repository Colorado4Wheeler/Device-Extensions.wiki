# Device Extensions Overview
Device Extensions is a plugin for the [Indigo](http://indigodomo.com) home automation platform for Mac.  Originally it was designed as a way to enhance [control pages](http://wiki.indigodomo.com/doku.php?id=indigo_7_documentation:overview#control_pages) by converting or otherwise manipulating the values of other device states, properties or configuration to represent a value more useful for your control page, although many people use the plugin for its ability to convert data in a number of ways rather than just for the sake of control pages.

Most notably Device Extensions performs the following functions:
* Read a variable, device state, device attribute or device property and convert the data to another format
* Represent an alternative device state in the Indigo user interface
* Wrap devices in order to manipulate some or all of the standard device functions or data
* Wrap and Alias devices to work with voice controlled home automation systems such as HomeKit (via [Homebridge Buddy](https://github.com/Colorado4Wheeler/Homebridge)), Amazon Echo (via [Alexa Hue Bridge](https://github.com/IndigoDomotics/alexa-hue-bridge)) or Google Assistant (TBD).

The plugin works by creating a device and then referencing other devices, variables and action groups from the configuration options and selecting the operation that you need it to perform, thus creating a new device with a new device state and new device functions - thereby extending the original referenced device.