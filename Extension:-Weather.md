# Weather Extension Device
Convert the value of any device state, attribute or property - including all weather plugin devices - to track and represent the following:

* Daily High Temperature
* Daily Low Temperature
* Daily High Humidity
* Daily Low Humidity
* Is It Raining?

**Introduced In:** Version 1.x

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

## Device Configuration

1. Weather Device: Can be ANY device in your Insteon network. You simply choose which states represent each piece of data (i.e., temperature). If you choose one of the popular weather plugins such as Weathersnoop, NOAA or WUnderground the state values will be populated automatically for you
2. Show Temps In: Primarily used in the Indigo device list to display temperatures in your preferred term
3. For Device State: The Indigo device list state can be dynamically changed to Current Temperature, Current Humidity, High Temperature, Low Temperature, High Humidity, Low Humidity
4. States: Select which state you want the plugin to get information from
5. Rain State Type: You can select if the rain state you are looking for is a string value or a boolean value
6. Rain Value: What the state should equal in order to set the state "Raining" to true

![](https://github.com/Colorado4Wheeler/Device-Extensions/blob/master/images/extension-weather.png)