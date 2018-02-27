# Relay To Dimmer Conversion Device

A filter sensor is a sensor device that will trigger when it's time to change a filter (or any other scheduled thing you can think of).  It was primarily based on the need to use a Filter Sensor in HomeKit and the desire to know when an HVAV filter needed changed based on how many hours the furnace had been running, but was coded to also allow for a more generic use of a time frame of days, weeks or months as well.

When used with your Indigo thermostat devices (including the particularly hard to work with Nest), it will monitor the number of hours that your HVAC fan is running - either when it is heating, cooling or just simply has the fan running for whatever reason - because all of these factors force particulates though your filter and dirty them.  Most filter manufacturers recommend changing a filter after 200 hours of use but since most people cannot determine their hour usage you get recommendations for anywhere between 1 and 3 months to change your furnace filter.  This plugin lets you be more exact if you choose.

**Introduced In:** Version 2.1.0

## Device In Interim Release

The device is still being developed and so it was added to an interim release, meaning if you don't download it from Git and install it then you won't see this new device.  This device will be officially released in 2.1.0.

## Support For Device Extensions

If you need help with Device Extensions you should use the [Device Extensions forum on the Indigo site](http://forums.indigodomo.com/viewforum.php?f=197) rather than using the issues system here since many users of this plugin don't have Git accounts or are unsure how to manage issues via Git.

## HomeKit Bridge Integration

This device is fully integrated into the [HomeKit Bridge](http://forums.indigodomo.com/viewforum.php?f=201) plugin and utilizes the HomeKit Bridge 3rd Party API to allow you to integrate directly into HomeKit.  Until the official release of 2.1.0 this is still experimental.

## Device State For UI

This device is a sensor and, as such, it operates around two primary states: **onState** and **sensorValue**.  The **onState** represents "On" when your filter needs changed while **sensorValue** represents the percentage of your filter's life still available.  Once you go past 100% of what you have defined as the useful life of your filter it will fall into the negatives so that you know, for example, that you are 2.9% more than the useful life of your filter:

![](https://github.com/Colorado4Wheeler/Device-Extensions/blob/master/images/device-filter-sensor-state-3.png)

But when you reset your filter you will return to 100% and an "Off" state:

![](https://github.com/Colorado4Wheeler/Device-Extensions/blob/master/images/device-filter-sensor-state-1.png)

And as your device "ticks" with each use of the HVAC fan or each minute that passes, it will be represented as how much filter life is left:

![](https://github.com/Colorado4Wheeler/Device-Extensions/blob/master/images/device-filter-sensor-state-2.png)

## Device Configuration

1. Optionally attach to the Voice API: If you have a supported Voice API plugin then this will allow you to connect to that plugin without having to use that plugins interface
2. Runtime Method: The way that you want the sensor to "tick" down to zero, it can be based on HVAC usage or time based on days, weeks or months
3. Runtime hours / Time span: When in HVAC mode runtime hours is how many hours of active HVAC run time until you want to trip the sensor while time span is how many days/weeks/months before you want to trip the sensor
4. On icon: The icon you want represented in the user interface when the sensor is "on" or tripped
5. Off icon: The icon you want represented in the user interface when the sensor is "off" or not tripped

![](https://github.com/Colorado4Wheeler/Device-Extensions/blob/master/images/device-filter-sensor-hvac.png)

### Sensor Method: Days
![](https://github.com/Colorado4Wheeler/Device-Extensions/blob/master/images/device-filter-sensor-days.png)

### Sensor Method: Weeks
![](https://github.com/Colorado4Wheeler/Device-Extensions/blob/master/images/device-filter-sensor-weeks.png)

### Sensor Method: Months
![](https://github.com/Colorado4Wheeler/Device-Extensions/blob/master/images/device-filter-sensor-months.png)

### Connecting to the Indigo Voice API
![](https://github.com/Colorado4Wheeler/Device-Extensions/blob/master/images/device-filter-sensor-voice-integration.png)