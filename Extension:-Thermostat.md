# Thermostat Extension Device

Using any valid Indigo thermostat device, either native or from a plugin, the following new abilities are provided to you:

* Represent temperature in F or C regardless of the "Parent" thermostat
* Have up to four presets that can be called to set the heat point, cool point, HVAC mode and fan
* Change the increment/decrement of heat or cool points from the default of 1 to any amount, giving you the ability to have, say, a control page change the temperature by X degrees on each tap instead of 1
* Auto preset time out allowing you to use a preset and have it return to where it started at the end of the time out
* Means to toggle the HVAC mode on and off with a single action in a control page

**Introducted In:** Version 2.0.4

## Support For Device Extensions

If you need help with Device Extensions you should use the [Device Extensions forum on the Indio site](http://forums.indigodomo.com/viewforum.php?f=197) rather than using the issues system here since many users of this plugin don't have Git accounts or are unsure how to manage issues via Git.

## Device State For UI
Once created you can have the Indigo device list represent any of the following as the device state:

* Current Temperature in F or C
* Current Humidity
* High Temperature
* Low Temperature
* High Humidity
* Low Humidity
* Preset Number
* Current Setpoint
* Cool Setpoint
* Heat Setpoint
* Operation Mode (heat/cool)

## Device Configuration

1. Device: Must be an Indigo thermostat device
2. Show Temps In: For the Indigo device list what will be shown, F or C
3. Presets: Gives you the ability to set your thermostat to a certain setting and easily toggle that setting on and off via an execution of the action or your control page. When you turn on a preset it will remember what the settings were before you turned it on and when you turn that preset back off (or turn another preset on) it will restore those settings. Great for chilly days when you might want to crank up the heat for a little while. Options are:
	* Set Cool Temperature: What to set the cooling temperature to
	* Set Heat Temperature: What to set the heating temperature to
	* Set Mode To: Set thermostat to cool, heat or auto
	* Set Fan To: Always on or Auto On (again, a preset that circulates your air for a while could be a good preset to have by setting this to Always On)
4. Default Set Mode: When saving the device what setpoint should be changed when you use the Smart Setpoint system
5. Opposite Mode Degree Offset: This automatically separates the heat and cool setpoints by this amount so when you set one the other stays in sync. For example if this is set to 5 and you increase the Smart Setpoint heating by 10 degrees the cooling will automatically be adjusted to 5 degrees above that
6. Preset Auto Off: How many minutes should pass before a preset automatically turns itself off. This can be zero for never. This is here to protect you from forgetting to turn off your preset and wondering why your house temperature is so off
7. Toggling System On/Off: For control pages this provides a single action to toggle between Heat and Off, Cool and Off or Auto and Off
8. Max Auto-Off Temperature: If a preset is turned off and the remembered temperature was higher than this number then this number will be used. For example, you have the heat set to 72 to warm up, then turn on a preset to go to 70, if this setting is 70 and you turn off your preset it won't return to 72 but instead to 70
9. Device State: What to show on the Indigo device list state as Current Temperature, Current Humidity, High Temperature, Low Temperature, High Humidity, Low Humidity, Preset Number, Current Setpoint, Cool Setpoint, Heat Setpoint or current Set Mode

![](https://github.com/Colorado4Wheeler/Device-Extensions/blob/master/images/extension-thermostat.png)