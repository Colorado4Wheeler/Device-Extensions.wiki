# Relay To Dimmer Conversion Device

This device allows you to use a relay (on/off) device as a dimmer (on/off/dim) device.  While that sounds quite simple, the methods needed to make this happen are complex because we are _giving_ a relay the ability to dim, now how do we do that?  

The application of this device type may be limited for some users at the moment, it's something that can be expanded for other uses but perhaps it's easier to describe why this device was created in the first place so you better understand it's purpose.

My curtains run on an [Add-A-Motor](https://www.amazon.com/gp/product/B01N8T8OLQ/ref=s9_acsd_hps_bw_c_x_2_w) device, which operates in this way: when you turn it on the motor starts pulling the curtain cord until it reaches a stop point, at which point the motor stops, you then turn off the outlet it's attached to and turn it on again to reverse directions.  So, essentially, the curtains operate as a "round robin" kind of device that needs to cycle all the way to the opposite side to come back again, there is no percentage of open or closed, until now.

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
![](https://github.com/Colorado4Wheeler/Device-Extensions/blob/master/images/relay-to-dimmer-state-2.png)
![](https://github.com/Colorado4Wheeler/Device-Extensions/blob/master/images/relay-to-dimmer-state-3.png)

## Device Configuration

1. Optionally attach to the Voice API: If you have a supported Voice API plugin then this will allow you to connect to that plugin without having to use that plugins interface
2. Source device: The relay device you want to connect to
3. On icon: The icon you want represented in the user interface when the sensor is "on" or tripped
4. Off icon: The icon you want represented in the user interface when the sensor is "off" or not tripped
5. Calibration mode: Explained below, but helps you calibrate each percentage of "brightness"

![](https://github.com/Colorado4Wheeler/Device-Extensions/blob/master/images/relay-to-dimmer-config.png)

### Calibration Mode

When you select the **Calibration Mode** option in the configuration it sets the device for a simple timed calibration.  First you need to make sure your device is in whatever "open" means to you because it will assume it is "open" or "on" when we start.

What follows is you turning on your device and turning it off when it reaches the stop point.  Then on again to get to the start point.  You do this three more times (for a total of 6 calibration tests) and the average is the time that will be used for this device from now own when you request for it to open or turn on to a certain percentage.

Once you complete the sixth calibration test the device will automatically leave calibration mode and will operate normally, with the exception that you now have brightness where none existed before.

During calibration you will be show log messages the entire time:

	#####################################################################
	# CALIBRATION MODE                                                  #
	#####################################################################
	# Your device is in calibration mode, all on/off commands will be   #
	# used for calibration for the next six cycles.  To calibrate       #
	# use the following steps:                                          #
	#                                                                   #
	# Before you begin make sure that your source is ON or OPEN.        #
	#                                                                   #
	# 1. Turn ON the device, OFF when source is OFF or CLOSED           #
	# 2. Turn ON the device, OFF when source ON or OPEN                 #
	# 3. Repeat steps 1-2 again (total of 6 ON/OFF cycles)              #
	#                                                                   #
	# When calibration is complete it will take the device out of       #
	# calibration mode and it can be controlled normally.               #
	#####################################################################

	   EPS - Device Extensions         

	#####################################################################
	# CALIBRATION #1 BEGIN                                              #
	#####################################################################

	   EPS - Device Extensions         sent "My Curtains" on
	   Sent INSTEON                    "Add-A-Motor OutletLinc" on
	   EPS - Device Extensions         

	#####################################################################
	# CALIBRATION #1 COMPLETE IN 12.0 SECONDS)                           #
	#####################################################################

	   EPS - Device Extensions         sent "My Curtains" off
	   Sent INSTEON                    "Add-A-Motor OutletLinc" off
	   EPS - Device Extensions         

	#####################################################################
	# CALIBRATION #2 BEGIN                                              #
	#####################################################################

	   EPS - Device Extensions         sent "My Curtains" on
	   Sent INSTEON                    "Add-A-Motor OutletLinc" on
	   EPS - Device Extensions         

	#####################################################################
	# CALIBRATION #2 COMPLETE IN 12.0 SECONDS)                           #
	#####################################################################

	   EPS - Device Extensions         sent "My Curtains" off
	   Sent INSTEON                    "Add-A-Motor OutletLinc" off
	   EPS - Device Extensions         

	#####################################################################
	# CALIBRATION #3 BEGIN                                              #
	#####################################################################

	   EPS - Device Extensions         sent "My Curtains" on
	   Sent INSTEON                    "Add-A-Motor OutletLinc" on
	   EPS - Device Extensions         

	#####################################################################
	# CALIBRATION #3 COMPLETE IN 12.0 SECONDS)                           #
	#####################################################################

	   EPS - Device Extensions         sent "My Curtains" off
	   Sent INSTEON                    "Add-A-Motor OutletLinc" off
	   EPS - Device Extensions         

	#####################################################################
	# CALIBRATION #4 BEGIN                                              #
	#####################################################################

	   EPS - Device Extensions         sent "My Curtains" on
	   Sent INSTEON                    "Add-A-Motor OutletLinc" on
	   EPS - Device Extensions         

	#####################################################################
	# CALIBRATION #4 COMPLETE IN 12.0 SECONDS)                           #
	#####################################################################

	   EPS - Device Extensions         sent "My Curtains" off
	   Sent INSTEON                    "Add-A-Motor OutletLinc" off
	   EPS - Device Extensions         

	#####################################################################
	# CALIBRATION #5 BEGIN                                              #
	#####################################################################

	   EPS - Device Extensions         sent "My Curtains" on
	   Sent INSTEON                    "Add-A-Motor OutletLinc" on
	   EPS - Device Extensions         

	#####################################################################
	# CALIBRATION #5 COMPLETE IN 12.0 SECONDS)                           #
	#####################################################################

	   EPS - Device Extensions         sent "My Curtains" off
	   Sent INSTEON                    "Add-A-Motor OutletLinc" off
	   EPS - Device Extensions         

	#####################################################################
	# CALIBRATION #6 BEGIN                                              #
	#####################################################################

	   EPS - Device Extensions         sent "My Curtains" on
	   Sent INSTEON                    "Add-A-Motor OutletLinc" on
	   EPS - Device Extensions         

	#####################################################################
	# CALIBRATION #6 COMPLETE IN 12.0 SECONDS)                           #
	#####################################################################

	   EPS - Device Extensions Warning 

	#####################################################################
	# CALIBRATION COMPLETE                                              #
	#####################################################################
	# Results:                                                          #
	#                                                                   #
	# Average time to cycle between OPEN and CLOSED: 12 seconds         #
	#####################################################################

### Connecting to the Indigo Voice API
![](https://github.com/Colorado4Wheeler/Device-Extensions/blob/master/images/relay-to-dimmer-voice-integration.png)