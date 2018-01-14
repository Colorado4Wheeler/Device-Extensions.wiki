# Color Hue Group Extension Device

An extension of the built in virtual device groups, this device group is designed specifically for RGBW Hue bulbs and allows you to have full control over the general function and color of all devices in the group.

**Introducted In:** Version 2.0.5

## Support For Device Extensions

If you need help with Device Extensions you should use the [Device Extensions forum on the Indio site](http://forums.indigodomo.com/viewforum.php?f=197) rather than using the issues system here since many users of this plugin don't have Git accounts or are unsure how to manage issues via Git.

## Device State For UI

The device state of this device will mimic any RGBW device in Indigo and all controls will pass through to the member devices.

## HomeKit / Homebridge Buddy Integration

This device is fully integrated into the [Homebridge Buddy](http://www.indigodomo.com/pluginstore/31/) plugin and utilizes the Homebridge Buddy 3rd Party API to allow you to integrate directly into HomeKit.  To integrate this device:

1. Check the box "Enable for HomeKit"
2. Select the Homebridge Buddy server to attach this device to
3. Select the type of device you want this to be in HomeKit

Now this device will automatically be monitored in Homebridge Buddy and any changes you make to it will save through to your Homebridge configuration.  This eliminates the need to include this device in the Homebridge Buddy server configuration.  To remove this from Homebridge/HomeKit simply uncheck the "Enable for HomeKit" checkbox.

## Device Configuration

1. Devices: A list of RGBW devices in Indigo, select all (via SHIFT-CLICK or CMD-CLICK) that will be a part of this group
2. Group goes ON when: This device (group) will show an ON state either when any device is on or when all devices are on (mimic behavior of Indigo virtual device groups)
3. When different sync to: You can choose to have all devices in this group synchronize together or you can make them independent of each other.  If you select to not sync then changing anything on a member device won't impact anything else, but if you select a device then all devices will always mirror the settings of that device.  For instance, if you set this to a device and then change the color of that device to red, all other devices in this group will turn red
4. Before group goes OFF reset colors: You can choose to have the bulbs always revert to a certain color and intensity when you turn the group off, otherwise they will return to the same color and intensity when they were turned off.  The default settings will return your devices to bright white.
5. Before group goes OFF options: set according the Indigo requirements for RGBW devices

![](https://github.com/Colorado4Wheeler/Device-Extensions/blob/master/images/extension-color-hue-group.png)