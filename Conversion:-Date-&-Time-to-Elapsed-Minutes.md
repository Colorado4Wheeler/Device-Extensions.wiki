# Conversion Extension Device: Convert a Date and Time Value to Elapsed Minutes

In this example you will learn how to create a device where the stored values and the UI state represent a conversion from any date and time stored in a device state or a variable and show how many minutes have elapsed since that time.

## Device Configuration

1. Select Use Device to use a device state or deselect it to use a variable value
2. Device: Any Indigo device and select device properties
3. Variable: Any Indigo variable
4. Date/Time Python Format: The format of the date/time you are converting using Python date/time values. This must exactly match the date/time you are converting. The default value is the format used in date/time variables assigned by Indigo and should be fine for the majority of your needs.

![](https://github.com/Colorado4Wheeler/Device-Extensions/blob/master/images/convert-datetime-to-elapsed.png)