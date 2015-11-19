WShuffler is a component designed to provide a mechanism for a user to set the order of a list of options. Its use is limited but is used, for example, to set the order of

## HTML output

WShuffler outputs a HTML div element containing a HTML select element and a group of HTML button elements. It outputs non-phrasing content and interactive form-bound controls and therefore must not be placed in any context which forbids these content categories.

## UI Properties

The following are the properties of WShuffler which are available for manipulation within an application and which have a UI or interaction consequence.

### The rows property

This property specifies the number of rows to show in the select. It is an optional property with no default value. If this property is not set then WShufflers's height will be determined by the user agent and is commonly 4 rows.

### The disabled property

A WShuffler may be disabled on page load. When disabled the WShuffler will not respond to user input or interaction. This property may be used in conjunction with [[WSubordinateControl]] controls to enable or disable content without making another server call.

### The hidden property

A WShuffler may be hidden on page load. When hidden the WShuffler is not available to any compliant user agent. It is present in the source and is not obscured in any way. This property is determined by a [[WSubordinateControl]]. When a WShuffler is hidden a [[WLabel]] associated with it is also hidden.

### The readOnly property

The `readOnly` property changes the output rendering of the WShuffler so that it appears as a appears as text output of the list of options available to the control. The control is not able to be interacted with by the user and does not return any value back to the application.

A WShuffler in a readOnly state may be the target of a [[WSubordinateControl]] or [[WAjaxControl]]. If it is the target of an AJAX action its state may be changed to remove the `readOnly` setting.

### The toolTip property

The `toolTip` property is an optional piece of text which can be used to provide a title attribute to the WShuffler's output element. This is then exposed in some user agents as a hover-effect "tool tip". This property may be used to create an accessible label equivalent for the component if the application design precludes the presentation of a visible label.

## Related components

* [[WMultiSelectPair]]
* [[WComponent form controls]]

## Further information

* [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WShuffler.html);
* [SchemaDoc](http://bordertech.github.io/wcomponents/schema/shuffler_xsd.html);
* [[List of WComponents]].
