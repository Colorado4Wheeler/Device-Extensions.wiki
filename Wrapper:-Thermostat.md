# Thermostat Wrapper

Device Extensions is getting some upgrades from just being conversions and extensions, wrappers are now being added and the first of the bunch is the Thermostat Wrapper.  A wrapper is just as the name implies, it wraps around another device to either modify the default behavior of the device or to add functionality that wasn't there before.  It can also be used as a "virtual" device that can have each function assigned to a different device or action group.

The wrapper concept is that you can optionally select any thermostat in Indigo to wrap (you don't have to actually wrap anything) and any function or value that you do not explicitly override will simply pass through to the selected thermostat.  For instance, if the only function you decide to override is the current temperature and humidity then those values will be retrieved from whatever devices and states you specify for them while the rest of the thermostats data and functions will pass through.

This was primarily designed as a way to get temperature sensor data to pass through to HomeKit since Homebridge-Indigo/Homebridge Buddy does not yet support independent temperature sensors.  While it shows in HomeKit as a thermostat, the desired result was achieved since the thermostat reads the temperature from the sensor.

**Introduced In:** Version 2.0.4, finalized in 2.1.0

## Device In Interim Release

The device is still being developed and so it was added to an interim release, meaning if you don't download it from Git and install it then you won't see this new device.

## Support For Device Extensions

If you need help with Device Extensions you should use the [Device Extensions forum on the Indio site](http://forums.indigodomo.com/viewforum.php?f=197) rather than using the issues system here since many users of this plugin don't have Git accounts or are unsure how to manage issues via Git.

## HomeKit / Homebridge Buddy Integration

This device is fully integrated into the [Homebridge Buddy](http://www.indigodomo.com/pluginstore/31/) plugin and utilizes the Homebridge Buddy 3rd Party API to allow you to integrate directly into HomeKit.  To integrate this device:

1. Check the box "Enable for HomeKit"
2. Select the Homebridge Buddy server to attach this device to
3. Select the type of device you want this to be in HomeKit

Now this device will automatically be monitored in Homebridge Buddy and any changes you make to it will save through to your Homebridge configuration.  This eliminates the need to include this device in the Homebridge Buddy server configuration.  To remove this from Homebridge/HomeKit simply uncheck the "Enable for HomeKit" checkbox.

## Indigo Thermostat UI Functionality

This device is dynamic, if you choose to wrap a thermostat then you will have all the controls on this thermostat that you have on that and you will be missing any controls as well.  When you define alternative data sources and actions it will dynamically alter the UI functionality of the device.  For example, lets say you don't wrap a thermostat and only use this to display the temperature of another sensor, then you will not have UI buttons to alter the set points, HVAC mode or fan modes: 

![](https://github.com/Colorado4Wheeler/Device-Extensions/blob/master/images/wrapper-thermostat-indigo-ui-partial.png)

But if you then add those functions from some other device the buttons will appear in the UI.

![](https://github.com/Colorado4Wheeler/Device-Extensions/blob/master/images/wrapper-thermostat-indigo-ui-full.png)

## Device State For UI

The device state will (currently) be the value of the temperature input.  It is planned to allow you to use any value but since this is a thermostat wrapper it should act as any other Indigo thermostat does.  One difference, however, is that you can modify the icon to be any supported Indigo icon.

## Device Configuration

1. Optionally select a Homebridge Buddy server, you can view more information on this on the [Homebridge Buddy Instructions](http://www.indigodomo.com/pluginstore/31/)
2. Select your configuration option: This allows you to wrap another thermostat, override the source for temperature or override the source for humidity (more planned in future releases)
3. Thermostat (Wrap a Thermostat): Select any valid Indigo thermostat to wrap
4. Object: This is currently read-only but indicates the data source for information, such as temperature or set points, or the object to handle functions, such as increase the heat set point or changing the fan mode
5. Device (for data fields): Any device in Indigo
6. State (for data fields): Any state or property of the selected device.  Upcoming upgrades will allow you to execute any action, including plugin actions, for the chosen device
7. Action (for function fields): Any action in Indigo
8. Clear Option Setting: If you no longer want to override that particular data set or function you can clear it and that data or function will pass through to the wrapped thermostat if selected or ignored if not
9. Icon When Idle: The default is to let Indigo automatically determine the icon but you can use any Indigo icon for the status

### Configurable Data and Functions
![](https://github.com/Colorado4Wheeler/Device-Extensions/blob/master/images/wrapper-thermostat-options.png)

### Wrap Thermostat
![](https://github.com/Colorado4Wheeler/Device-Extensions/blob/master/images/wrapper-thermostat-wrap.png)

### Data Sources (Temperature, Humidity, Heat/Cool Set Points)
![](https://github.com/Colorado4Wheeler/Device-Extensions/blob/master/images/wrapper-thermostat-temperature.png)

### Functions (Set Heat/Cool Set Point, HVAC Mode, Fan Mode)
![](https://github.com/Colorado4Wheeler/Device-Extensions/blob/master/images/wrapper-thermostat-increasesetpoint.png)