# Control Pages

This plugin was originally designed for heavy use in control pages so that you can easily display values other than what the native device may allow as well as to allow you to control your devices in a more friendly touch-screen way, such as being able to single tap a thermostat to cycle through the various mode (off/auto/heat/cool).

## Room-O-Matic

If you were using the Acme Future Home C-Panel System then you can discontinue the use of that plugin in favor of using Device Extensions since this plugin replaces all functionality of that legacy plugin as well as adds considerably more.

### One-Touch Set Points (Smart Setpoints)

A lot of what drove me to write this plugin is the ability to use control pages the way I want to use them and, in some cases, to use the [Room-O-Matic](http://forums.indigodomo.com/viewtopic.php?f=193&t=14371) in the way that I always envisioned it. 

The Smart Setpoint was designed with ROM in mind. On ROM I have a single LED display and a single set of Increase/Decrease buttons. My need was to use that single display and single set of buttons to change BOTH the heat setpoint and the cool setpoint on my thermostat and have the display show the correct thing. Smart Setpoint is designed around being able to do more with less, so it also gives the ability to turn the system on and off with a single button, turn the fan from always on to auto on with a single button, change presets with a single button and have a toggle to switch my "increase/decrease" buttons to change either the heat or cool setpoint depending on if the "Set Mode" toggle is true or false.

### Room-O-Matic Thermostat Screenshot

![](https://github.com/Colorado4Wheeler/Device-Extensions/blob/master/images/rom-comfort-master.jpg)

## Examples Of Use

**Example: You have some really cool device state graphics representing On/Off (true/false) states that you want to use statically but don't want to copy the same image to the static images folder**
* Device: Conversion Extension
* Device: Select the device and select any state on the list (it doesn't matter which you choose)
* Device: Choose the option to Always True
* Control Page: Instead of using a static image instead use a device state and select your new extended device (which is always True) and connect any action to it that you want
* Your "static" image now uses the device's image for True (or on, open, etc) or False depending on which option you selected

**Example: A plugin you use has a state of "isInactive" and it's true or false, but you want a true/false state for "isActive" and want to create your own extra state**
* Device: Conversion Extension
* Device: Select the device and select the "isInactive" state in the state list
* Device: Choose the option to Convert State to Boolean
* Device: For the True value enter "false" (without the quotes) and for the False value enter "true" (without the quotes)
* This device will now have a state opposite of the state of the device you selected

**Example: Room-O-Matic Thermostat Control**
* Device: Thermostat Extension 
* Control Page: 
   * Image 1: IncreaseButton.png
   * Image 2: DecreaseButton.png
   * Image 3: ToggleSetpoint.png
   * Var State Text: Thermostat Extension Current Setpoint State
   * Control Page Action: Press ToggleSetPoint.png and the Thermostat Extension toggles between setting the heat or cool setpoint
   * Control Page Action: Press IncreaseButton.png and it will increase the setpoint of whichever mode we are in
   * Control Page Action: Press DecreaseButton.png and it will decrease the setpoint of whichever mode we are in

**Example: Pause and Resume Sprinklers When It Rains While Watering**
* Device: Irrigation Extension
* Configuration: Check the box for Enable rain management
* Configuration: Set the device to my Weathersnoop device
* Configuration: Set the state to the "weather" state
* Configuration: Set the state type to String
* Configuration: Set the state value to "Rain"
* Configuration: Set the If raining action to "Pause and resume when clear"
* Configuration: Check the box to "Stop sprinklers if condition lasts more than one hour" (yea, it sounds like a viagra commercial, I know....)
* What will happen: Whatever you have in Indigo to start your watering kicks in, this will cause the device to start tracking the zone's run time remaining as well as the total time remaining for the entire schedule.  While watering it starts to rain and the Weathersnoops "weather" state changes to "Rain", the plugin picks that up and knows it is now raining and as a result immediately pauses your sprinkler schedule.  While paused it is constantly updating a "Schedule paused time remaining until hard stop" ticking down.  It rains for 45 minutes and stops, Weathersnoop now shows "weather" as "Partly Cloudy" so the plugin knows the rain is over and resumes your schedule where it left off.   Alternatively it rains for an hour or more, once it hits an hour your sprinklers are automatically changed from "paused" to "stopped".