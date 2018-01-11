# Conversion Extension Device: Convert a Device State or Variable to Boolean

In this example you will learn how to create a device where the stored values and the UI state represent a conversion from any Indigo device state to a boolean (true/false) value.

## Device Configuration

1. Select Use Device to use a device state or deselect it to use a variable value
2. Device: Any Indigo device
3. Variable: Any Indigo variable
4. State: Any state you want to convert
6. Action: Convert State To Boolean: Converts any device state to a boolean value. This is handy for control pages when you want an indicator showing if some particular device state is true
7. True / False Values: Whatever the state must equal to be either true or false. While you can use both conditions, you might only want to use a single condition since if neither condition passes or both conditions pass the result will be false. You can If-Then-Else this by using the world *ELSE* (not case sensitive) as one of the values

![](https://github.com/Colorado4Wheeler/Device-Extensions/blob/master/images/convert-state-to-boolean.png)