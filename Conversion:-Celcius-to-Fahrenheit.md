# Conversion Extension Device: Celcius to Fahrenheit

In this example you will learn how to create a device where the stored values and the UI state represent a conversion from Celsius to Fahrenheit or Fahrenheit to Celsius.

## Device Configuration

1. Select Use Device to use a device state or deselect it to use a variable value
2. Device: Any Indigo device
3. Variable: Any Indigo variable
4. State: Any number state on the device that represents the temperature you want to convert
5. Action: Convert Celsius to Fahrenheit / Fahrenheit to Celsius: Convert any numeric state from one measurement to another, this will show in your Indigo device list as the converted temperature
6. Decimal Precision: How many decimals the end result should round to. If set to zero the return value will be an integer (i.e., 74.3 will return as 74, not 74.0)

![](https://github.com/Colorado4Wheeler/Device-Extensions/blob/master/images/convert-c2f.png)