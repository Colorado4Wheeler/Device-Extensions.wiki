# Filter Sensor

A filter sensor is a sensor device that will trigger when it's time to change a filter (or any other scheduled thing you can think of).  It was primarily based on the need to use a Filter Sensor in HomeKit and the desire to know when an HVAV filter needed changed based on how many hours the furnace had been running, but was coded to also allow for a more generic use of a time frame of days, weeks or months as well.

When used with your Indigo thermostat devices (including the particularly hard to work with Nest), it will monitor the number of hours that your HVAC fan is running - either when it is heating, cooling or just simply has the fan running for whatever reason - because all of these factors force particulates though your filter and dirty them.  Most filter manufacturers recommend changing a filter after 200 hours of use but since most people cannot determine their hour usage you get recommendations for anywhere between 1 and 3 months to change your furnace filter.  This plugin lets you be more exact if you choose.

Device Extensions is getting some upgrades from just being conversions and extensions, wrappers are now being added and the first of the bunch is the Thermostat Wrapper.  A wrapper is just as the name implies, it wraps around another device to either modify the default behavior of the device or to add functionality that wasn't there before.  It can also be used as a "virtual" device that can have each function assigned to a different device or action group.

The wrapper concept is that you can optionally select any thermostat in Indigo to wrap (you don't have to actually wrap anything) and any function or value that you do not explicitly override will simply pass through to the selected thermostat.  For instance, if the only function you decide to override is the current temperature and humidity then those values will be retrieved from whatever devices and states you specify for them while the rest of the thermostats data and functions will pass through.

This was primarily designed as a way to get temperature sensor data to pass through to HomeKit since Homebridge-Indigo/Homebridge Buddy does not yet support independent temperature sensors.  While it shows in HomeKit as a thermostat, the desired result was achieved since the thermostat reads the temperature from the sensor.

**Introduced In:** Version 2.0.4, finalized in 2.1.0

## Device In Interim Release

The device is still being developed and so it was added to an interim release, meaning if you don't download it from Git and install it then you won't see this new device.  This device will be officially released in 2.1.0.

## Support For Device Extensions

If you need help with Device Extensions you should use the [Device Extensions forum on the Indigo site](http://forums.indigodomo.com/viewforum.php?f=197) rather than using the issues system here since many users of this plugin don't have Git accounts or are unsure how to manage issues via Git.

## HomeKit / Homebridge Buddy Integration

This device is fully integrated into the [Homebridge Buddy](http://www.indigodomo.com/pluginstore/31/) plugin and utilizes the Homebridge Buddy 3rd Party API to allow you to integrate directly into HomeKit. 

## Indigo Thermostat UI Functionality

This device is dynamic, if you choose to wrap a thermostat then you will have all the controls on this thermostat that you have on that and you will be missing any controls as well.  When you define alternative data sources and actions it will dynamically alter the UI functionality of the device.  For example, lets say you don't wrap a thermostat and only use this to display the temperature of another sensor, then you will not have UI buttons to alter the set points, HVAC mode or fan modes: 

![](https://github.com/Colorado4Wheeler/Device-Extensions/blob/master/images/wrapper-thermostat-indigo-ui-partial.png)

But if you then add those functions from some other device the buttons will appear in the UI.

![](https://github.com/Colorado4Wheeler/Device-Extensions/blob/master/images/wrapper-thermostat-indigo-ui-full.png)

## Device State For UI

The device state will (currently) be the value of the temperature input.  It is planned to allow you to use any value but since this is a thermostat wrapper it should act as any other Indigo thermostat does.  One difference, however, is that you can modify the icon to be any supported Indigo icon.

## Device Configuration

1. Optionally select a Homebridge Buddy server, you can view more information on this on the [Homebridge Buddy Instructions](https://github.com/Colorado4Wheeler/Device-Extensions/wiki/HomeKit-Integration)
2. Select your configuration option: This allows you to wrap another thermostat, override the source for temperature or override the source for humidity (more planned in future releases)
3. Thermostat (Wrap a Thermostat): Select any valid Indigo thermostat to wrap - this device will take over any functions or data that you do not explicitly define as having an override, so if you wrap your thermostat and do not define an action to, say, set the heat set point then your "master" thermostat will receive that command.  You do not have to wrap anything at all, this is optional, and then your thermostat will only be as capable as the data and functions you define.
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