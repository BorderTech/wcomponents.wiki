WTextField is a component for creating a text input field.

## HTML output

A WTextField will output a HTML input element in the text state. This is an interactive, form bound control and therefore may not be used in any context where the content model forbids this content category.

If the readOnly property is set then the output will be a HTML span element containing the text value of the component.

## UI Properties of WTextField

The following are the properties of WTextField which are available for manipulation within an application and which have a UI or user input consequence.

### The size property

This property is used to set the size of the displayed text input. The size of a text input is this number in ems in the default fixed-width font of the user agent.

This property has no default and if not specified the user agent will determine the width of the text field. In addition, this property is not enforced in read-only mode.

[[WField]] has a property inputWidth. This property, if set, will over-ride the WTextField's size property. This is most commonly used to set all text style input controls and text areas to the same width within a WFieldLayout (for example, and most commonly, 100% of the available space).

### The maxLength property

This property is an Integer value which indicates the maximum number of characters which can be entered into the WTextField. When this value is reached the input will not accept any further characters until at least one character is deleted. This is based on characters, not on bytes, and is character set dependent.

### The minLength property

This property is an Integer value which indicates the minimum number of characters which should be entered into the WTextField if any input is added at all. This is based on characters, not on bytes, and is character set dependent.

#### minLength does not imply mandatory
Setting a minLength will not automatically make the WTextField mandatory. The minLength is validated only if the WTextField has user input. To make a WTextField mandatory use the required property. These properties may be used in conjunction to enforce a required minimum content input by the user.

### The disabled property

A WTextField may be disabled on page load. When disabled the WTextField will not respond to user input or interaction.

This property may be used in conjunction with [[WSubordinateControl]] controls to enable or disable content without making another server call.

### The hidden property

A WTextField may be hidden on page load. When hidden the WTextField is not available to any compliant user agent. It is present in the source and is not obscured in any way. This property is determined by a [[WSubordinateControl]]. When a WTextField is hidden a [[WLabel]] associated with it is also hidden.

### The readOnly property

The readOnly property changes the output rendering of the WTextField so that it appears as text output of the value of the control (converted to a predetermined human readable, unambiguous date format). The control is not able to be interacted with by the user and does not return any value back to the application.

A WTextField in a readOnly state may be the target of a [[WSubordinateControl]] or [[WAjaxControl]]. If it is the target of an AJAX action its state may be changed to remove the readOnly setting.

### The required property

This property marks a WTextField as being a mandatory field in the UI using the required attribute. The [[WLabel]] for the component is also decorated with a visual indicator that the component is mandatory.

### The toolTip property

The toolTip property is an optional piece of text which can be used to provide a title attribute to the WTextField's output element. This is then exposed in some user agents as a hover-effect "tool tip". This property may be used to create an accessible label equivalent for the component if the application design precludes the presentation of a visible label.

### The pattern property

The pattern property is used to indicate the format which the content of the field must meet. This is expressed as a JavaScript regular expression. If this property is set then the [[WLabel]] for the WTextField must include an indication what for required format is in a form which is understandable to users; this indication may be included in the [[WLabel]] hint or the component's toolTip.

### The buttonId property

This property is used to create a relationship between the WTextField and a WButton for controlling form submission when the user presses the `ENTER` key. This setting is not used if the WTextField is also an AJAX controller. See Setting what component submits a form when the user presses the `ENTER` key for more information.

## Access Keys

A [[WLabel]] for a WTextField may be given an [[access key|Using Access Keys]] to provide rapid keyboard access.


## Related components

* [[WComponent form controls]]
* [[WDateField]]
* [[WEmailField]]
* [[WMultiTextField]]
* [[WNumberField]]
* [[WPartialDateField]]
* [[WPasswordField]]
* [[WPhoneNumberField]]
* [[WTextArea]]

## Further information

* [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WTextField.html);
* [SchemaDoc](http://bordertech.github.io/wcomponents/schema/textField_xsd.html);
* [HTML Specification](https://html.spec.whatwg.org/multipage/forms.html#the-input-element);
* [[List of WComponents]].
