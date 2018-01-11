# Conversion Extension Device: Convert to String and Trim Result

In this example you will learn how to create a device where the stored values and the UI state represent a conversion from a string value where you have trimmed any portion of the beginning or ending of the string.  The trimming doesn't have to be limited to white space, it will count in the number of characters configured.

## Device Configuration

1. Select Use Device to use a device state or deselect it to use a variable value
2. Device: Any Indigo device
3. Variable: Any Indigo variable
4. State: Any state you want to convert
5. Action: Convert to String will take any state value and convert it to a string. For example you may want to convert a boolean True/False to "true" or "false" or a number to a string, etc. While this is fairly pedestrian in its uses the net three fields might give you more reasons why you may want this conversion
6. Max String Length: If you are trying to squeeze a state value into something else you may want to truncate the value. Say you have a date of 07/01/2016 09:23:14 but want to get only the date out of it, you could have a string length of 10 and return only the date value of that state
7. Remove beginning characters: Takes this many characters off the start of the string, so taking 5 characters off the string "The big brown fox jumps" becomes "ig brown fox jumps" instead
8. Remove end characters: Takes this many characters from the end of the string
9. You can use a combination of all the fields to extract the "center" value of a string, if you trim the first 2 and last 3 characters from the phrase "The big brown fox" you end up with "e big brown "

![](https://github.com/Colorado4Wheeler/Device-Extensions/blob/master/images/convert-string-and-trim.png)