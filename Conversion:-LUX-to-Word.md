# Conversion Extension Device: Convert a LUX Value to a Word

In this example you will learn how to create a device where the stored values and the UI state represent a conversion from any LUX representation to a phase of what that LUX actually means in human-readable terms.

## Device Configuration

1. Select Use Device to use a device state or deselect it to use a variable value
2. Device: Any Indigo device
3. Variable: Any Indigo variable
4. Action: Convert Lux to Word State: Yes, this is an odd conversion but one I found myself wanting. I have devices that show the Lux light level in a room but always wonder "Is 200 considered light or dark", this clears that up by converting the Lux value to an actual word state so I can create triggers that say "If room is Dim Indoors then turn on lights when motion detected".
5. Adjustment: If the device you are referencing uses a LUX maximum of less than 100,001 (the normal max LUX rating) then you can use this field to adjust it appropriately, enter the maximum as a decimal.  For instance, the Fibaro motion sensor will report LUX up to 32,767 so you would enter .32,767 as the value.  This translates as "instead of 100,001 being direct sunlight max LUX, 32,676 is direct sunlight max LUX"

![](https://github.com/Colorado4Wheeler/Device-Extensions/blob/master/images/convert-lux-to-word.png)