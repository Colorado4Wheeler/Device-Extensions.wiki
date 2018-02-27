# Relay To Dimmer Conversion Device

This device allows you to use a relay (on/off) device as a dimmer (on/off/dim) device.  While that sounds quite simple, the methods needed to make this happen are complex because we are _giving_ a relay the ability to dim, now do we do that?  

The application of this device type may be limited for some users at the moment, it's something that can be expanded for other uses but perhaps it's easier to describe why this device was created in the first place so you better understand it's purpose.

My curtains run on an Add-A-Motor device, which operates in this way: when you turn it on the motor starts pulling the curtain cord until it reaches a stop point, at which point the motor stops, you then turn off the outlet it's attached to and turn it on again to reverse directions.  So, essentially, the curtains operate as a "round robin" kind of device that needs to cycle all the way to the opposite side to come back again, there is no percentage of open or closed, until now.

While this device could potentially be modified for many different uses, it's purpose is this: you calibrate the amount of time it takes for a full circuit of whatever is attached to your relay device and then you can determine how to set that device to a certain percentage based on the time it takes.  For instance, if a full circuit averages 10 seconds to go from one thing to the next then you can calculate that the halfway point is 5 seconds of on time.

That is how this device works, and the reason why it may be more specific than some users need is because it is based on a motor that reverses when it reaches the end of it's run, so all calculations for percentage is based on potentially having to complete a circuit.  For example, if you open a curtain to 50% and decide you want it open 75% you need to first close it, then open it to the proper percentage.  

For lack of a better term, I'm calling this as being targeted towards a Powered Self Reversing Motor.  There.  Could this be changed to support a motor that doesn't require power cycling?  Of course.  How about one that as to wait 30 seconds first?  Yes.  But for now it supports what I've described.

**Introduced In:** Version 2.1.0

## Device In Interim Release

The device is still being developed and so it was added to an interim release, meaning if you don't download it from Git and install it then you won't see this new device.  This device will be officially released in 2.1.0.

## Support For Device Extensions

If you need help with Device Extensions you should use the [Device Extensions forum on the Indigo site](http://forums.indigodomo.com/viewforum.php?f=197) rather than using the issues system here since many users of this plugin don't have Git accounts or are unsure how to manage issues via Git.

## HomeKit Bridge Integration

This device is fully integrated into the [HomeKit Bridge](http://forums.indigodomo.com/viewforum.php?f=201) plugin and utilizes the HomeKit Bridge 3rd Party API to allow you to integrate directly into HomeKit.  Until the official release of 2.1.0 this is still experimental.

## Device State For UI

This device appears in the UI like any dimmer device and it acts the same way:

![](https://github.com/Colorado4Wheeler/Device-Extensions/blob/master/images/relay-to-dimmer-state-1.png)
![](https://github.com/Colorado4Wheeler/Device-Extensions/blob/master/images/relay-to-dimmer-state-1.png)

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