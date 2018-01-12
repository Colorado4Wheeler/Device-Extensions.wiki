# Device Extensions FAQ

Device Extensions has been around for a while and it's fairly easy to use and well documented, but that doesn't mean that some folks may still have questions.  As more of these instances pop up I'll try to document them here for clarity.

### Where do I get support if I need it?

If you need help with Device Extensions you should use the [Device Extensions forum on the Indio site](http://forums.indigodomo.com/viewforum.php?f=197) rather than using the issues system here since many users of this plugin don't have Git accounts or are unsure how to manage issues via Git.

### Why does it use so much memory?

It doesn't really use much memory, generally between 20MB and 60MB, depending on how many plugins you have installed.  You'll see many smaller plugins use 15MB, so our plugin really isn't massive at all.  One of the reasons it uses so much memory is because it provides functionality that is generally **only** found in native Indigo functions, such as being able to call any action of any other plugin.  The only way to achieve this is to read through all of the information of each of your enabled plugins and store that all in memory so that we know when you ask to, for instance, tell your SecuritySpy plugin to send Front Camera to Preset 5 that we can do that, otherwise you would have to do that all in an action group and then have Device Extensions call the action group, thereby creating two Indigo objects instead of one.

Again, this isn't really much memory to speak of when you consider that you are likely running Indigo on at least 4GB of memory.

To see what this means take a look at the following selection list for a lock that Device Extensions presents to you when you select the state or property you want to access, it's more than just Python variable state names, it's a very Indigo native looking format of states and properties you can choose from, making Device Extensions much friendlier than many other plugins:

![](https://github.com/Colorado4Wheeler/Device-Extensions/blob/master/images/devices-native-properties.png)

### Why is the CPU utilization higher than other plugins?

Most plugins that do nothing until called will take 0.1% of your CPU (bear in mind that on a Mac if you have 2 CPU's that you can use 200% CPU, so 1/20th of a percent is tiny) but Device Extensions will use 0.3% to 0.4% when idle and 0.4% to 1.9% when active.  Once again, this is NOT a lot of CPU time.

Consider what Device Extensions is doing, it's monitoring the state of many other devices so it can convert the data on those the devices or variables the instant it changes.  This type of active monitoring means that, even at idle, every time a change on ANY device in Indigo is performed that Device Extensions is notified of that change so it can decide if it's important or not (it's at this time you might see a larger 1.9% spike).

I've engineered the plugin to be as efficient as possible, I have a large library that filters out all the extra traffic and only goes active for devices that you are referencing and the data on those devices that you are manipulating and it is done in a fraction of a second.

What all of this means is that you'll be running 0.4% of your 200% processor time listening for events and then perhaps jump to 2% when an interesting message comes in and maybe up to 5% if heavy processing is needed.  It would take a LOT of processing to happen to jump to 5%.