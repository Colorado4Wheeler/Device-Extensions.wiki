# Device Extension Actions

One of the primary features of Device Extensions was to enhance control pages, so there are a number of actions that you can invoke from Indigo dialogs and control pages.

![](https://github.com/Colorado4Wheeler/Device-Extensions/blob/master/images/actions-list.png)

## Support For Device Extensions

If you need help with Device Extensions you should use the [Device Extensions forum on the Indio site](http://forums.indigodomo.com/viewforum.php?f=197) rather than using the issues system here since many users of this plugin don't have Git accounts or are unsure how to manage issues via Git.

***

## General Actions

### Conversion Action

This action is nearly identical to the [normal conversion device](https://github.com/Colorado4Wheeler/Device-Extensions/wiki/Conversion-Devices) except it can be called from an action, trigger or schedule and doesn't require a device at all.  You can direct the converted result to the console log, a variable, text-to-speech (with or without Airfoil) or all three.

**Introduced In:** Version 2.1.0

![](https://github.com/Colorado4Wheeler/Device-Extensions/blob/master/images/actions-conversion.png)

![](https://github.com/Colorado4Wheeler/Device-Extensions/blob/master/images/actions-conversion-menu.png)

**Action In Interim Release**

The action is still being developed and so it was added to an interim release, meaning if you don't download it from Git and install it then you won't see this new action.  This action will be officially released in 2.1.0.

## Device Actions

### Force Off

This is currently the only action available for conversion actions and allows for you to force a state to off without issuing and "off command".  This is handy for URL devices that don't report their status back, you can force them to an off state at a scheduled time to ensure the state of your device is at least somewhat similar to the device being referenced.

**Introduced In:** Version 1.x

### Extended Speech

This action gives you the ability to connect to your system output or any Airfoil speaker, have it speak a phrase and then disconnect. 

You can include up to 10 variables and/or device states into your speech string.

The Airfoil connect and disconnect is handy if you want to direct notifications to different speakers in different rooms or different speakers for different notifications rather than just what is currently and default connected.

One of the primary reasons for creating this, considering there is another great plugin called [Announcements](https://github.com/DaveL17/Announcements) by DaveL17 is that Dave's plugin doesn't yet support Airfoil as an output source and that Device Extensions is callable via an action rather than being a device.

**Introduced In:** Version 2.1.0

![](https://github.com/Colorado4Wheeler/Device-Extensions/blob/master/images/action-extended-speech-1.png)

The speech action allows you to add keywords to what you want to say, such as using `%%v:ID%%` to add the variable with that ID to inject into the spoken phrase:

![](https://github.com/Colorado4Wheeler/Device-Extensions/blob/master/images/action-extended-speech-2.png)

Or you can use `%%ds:ID|STATENAME%%` to inject the state of STATENAME of device ID into the spoken phrase (note that the pipe symbol must exist between ID and STATENAME):

![](https://github.com/Colorado4Wheeler/Device-Extensions/blob/master/images/action-extended-speech-3.png)

**Action In Interim Release**

The action is still being developed and so it was added to an interim release, meaning if you don't download it from Git and install it then you won't see this new action.  This action will be officially released in 2.1.0.

***

## Thermostat Actions

Some of these actions have since been incorporated into Indigo natively and you may no longer need to use Device Extensions for.  To get an idea of how single button actions can enhance your control pages take a look at the [Room-O-Matic](http://forums.indigodomo.com/viewtopic.php?f=193&t=14371) (for more information about how to utilize this plugin for Room-O-Matic you can check out [the wiki page that talks about this](https://github.com/Colorado4Wheeler/Device-Extensions/wiki/Control-Pages-&-Room-O-Matic)) page for thermostat controls and you can see how the actions allow us to have a minimal control page design with maximum functionality.

![](https://github.com/Colorado4Wheeler/Device-Extensions/raw/master/images/rom-comfort-master.jpg)

### Toggle Fan

You can toggle your fan between auto and on, eliminating the need for two different buttons or actions to complete the task.

### Toggle Heating/Cooling Set Mode

This is more of an internal routine that allows you to use the Increase/Decrease Set Mode Setpoint to adjust your cooling or heating set points with a single set of controls.

### Toggle System On/Off

This lets you turn your HVAC mode on and off, handy if you want to have a single button or action that will turn on your AC or furnace for a little while but be able to turn it all off and not continuously heat or cool your space.

### Toggle Presets

You can toggle your thermostat presets 1-4 on and off as needed with a single action.


***

## Irrigation Actions

Just like thermostats, these are intended to give you single button or action execution to accomplish more complex things.

### Toggle Zone 1-8 On/off

Single action/button option to turn on and off any zone in your irrigation system.

### Turn On Zone

Turn on any zone by the zone number.

### Quick Pause Schedule

Will pause your irrigation for a user defined period of time, this is handy if you want to stop your sprinklers for just a few minutes to allow for a delivery or to adjust a sprinkler head.  This is not limited to just a few minutes, you can determine how long you want to pause for.  

It should be noted that this is still experimental.