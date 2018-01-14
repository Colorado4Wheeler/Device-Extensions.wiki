# Irrigation Extension Device

Using any valid Indigo irrigation controller device, either native or from a plugin, the following new abilities are provided to you:

* Automatic rain control (turn off when rain is detected) using any Indigo device, including all weather devices, with the ability to either stop the running schedule or pause it until the selected device no longer reports a rain condition
* Automatically resume a paused schedule and pick up right where it left off

**Introduced In:** Version 1.x

## Support For Device Extensions

If you need help with Device Extensions you should use the [Device Extensions forum on the Indio site](http://forums.indigodomo.com/viewforum.php?f=197) rather than using the issues system here since many users of this plugin don't have Git accounts or are unsure how to manage issues via Git.

## Device State For UI
Once created you can have the Indigo device list represent any of the following as the device state:

* Zone run time remaining as HH:MM:SS, HH:MM, MM:SS, MM or :SS
* All zone times remaining, aka the time remaining for the full schedule
* Current running zone name
* If the schedule is paused

## Device Configuration

1. Device: Must be an Indigo sprinkler device
2. Time Format: Show time remaining (zone time, total schedule time, stop timer) in HH:MM:SS or MM:SS. For Room-O-Matic 2 (coming soon) I added this option in order to stay within the theme of using 4 digits for LED displays
3. Enable Rain Management: If enabled, when rain is detected the sprinklers will either stop, pause, pause then resume when clear or be ignored
4. Device with Rain Detection: Any Indigo device in your network can be used as the means to determine if it is raining
5. State Indicating Rain: Which state on the selected Rain Detection device do you want to use as the indication of rain
6. Rain State Type: Is the state a boolean (true/false) or string value
7. If Raining: The action you want to take when rain is detected from the Rain Detection device
8. Stop Sprinklers: If enabled, a timer will track how long your sprinklers have been stopped due to rain, if an hour passes and it's still raining then it will stop the sprinklers (instead of pausing)
9. Remember Last Schedule Ran: If unchecked then when your sprinklers are turned off or when you start a zone manually the schedule states will represent the default durations defined in your sprinkler device, if checked then the default states will never be used and only genuine "scheduled zone runs" will. This allows you to always know what the last run schedule run times were.

![](https://github.com/Colorado4Wheeler/Device-Extensions/blob/master/images/extension-irrigation.png)