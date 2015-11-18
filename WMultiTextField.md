WMultiTextField is a component for creating a multi-input tool from a sequence of single line text fields.

## HTML output

WMultiTextField outputs a HTML fieldset element. The text input elements are then placed inside this fieldset. WMultiTextField outputs non-phrasing content and form-related interactive content and must not be used in any context which forbids these content categories.

## Labeling a WMultiTextField

All WMultiTextField in a UI must be associated with a label. This may be done using:

* [[WLabel]] (preferred) this is required if the label must be visible in the UI; or
* using the `toolTip` property if the label does not have to be visible in the UI.

The [[WLabel]] for a WMultiTextField is output as the fieldset's legend element. The appearance and position of this [[WLabel]] is normally that of a legend. However, if the WMultiTextField is in a [[WField]] then the legend will be styled and positioned to appear like a label.

## UI Properties

The following are the properties of WMultiTextField which are available for manipulation within an application and which have a UI or interaction consequence.

### The min property

This property is an integer and is used to set a minimum number of unique values which should be entered if any value is entered. It should not be specified as 1; if the component must have a value entered then the required property should be used, if the component is optional and the minimum number of entries, if any are made, is 1 then setting the min property is superfluous and merely adds unnecessary testing overhead. If this property is set then the minimum number of values which are to be entered should be indicated in the [[WLabel]] for the component.

#### min does not imply mandatory
Setting a `min` will not automatically make the component mandatory. The `min` is validated only if the user has made at least one entry. To make a component mandatory use the `required` property. These properties may be used in conjunction to enforce a required minimum number of entries by the user.

### The max property

This property is an integer and is used to set a maximum number of unique values which may be entered. If this property is set then an indication of the maximum number of allowed entries should be given to the user within the associated [[WLabel]].

### The size property

This property is used to set the size (width) of the displayed text inputs. The actual width is determined by the user agent based on this property. This property has no default and if not specified the user agent will determine the width of the text field. This property is not enforced in read-only mode.

### The maxLength property

This property is an Integer value which indicates the maximum number of characters which can be entered into the input fields in WMultiTextField. When this value is reached the input will not accept any further characters until at least one character is deleted. This is based on characters, not on bytes, and is character set dependent.

### The disabled property

A WMultiTextField may be disabled on page load. When disabled the WMultiTextField will not respond to user input or interaction and all text fields will be disabled. This property may be used in conjunction with [[WSubordinateControl]] controls to enable or disable content without making another server call.

### The hidden property

A WMultiTextField may be hidden on page load. When hidden the WMultiTextField is not available to any compliant user agent. It is present in the source and is not obscured in any way. This property is determined by a [[WSubordinateControl]]. When a WMultiTextField is hidden a [[WLabel]] associated with it is also hidden.

### The readOnly property

The `readOnly` property changes the output rendering of the WMultiTextField so that it appears as a text representation of the control. The control is not able to be interacted with by the user and does not return any value back to the application. Only those values which were entered according to the last submitted state of the control are output in `readOnly` mode.

A WMultiTextField in a readOnly state may be the target of a [[WSubordinateControl]] or [[WAjaxControl]]. If it is the target of an AJAX action its state may be changed to remove the readOnly setting.

### The toolTip property

The `toolTip` property is an optional piece of text which can be used to provide a title attribute to the WMultiTextField's output element (fieldset or div). This is then exposed in some user agents as a hover-effect "tool tip". This property may be used to create an accessible label equivalent for the component if the application design precludes the presentation of a visible label.

### The required property

This property marks a WMultiTextField as being a mandatory field in the UI. The [[WLabel]] for the component is also decorated with a visual indicator that the component is mandatory. When a WMultiTextField is marked as mandatory no individual check box is mandatory. Mandatory indicates that at least one option must be selected.

## Related components

* [[WComponent form controls]]
* [[WTextField]]

## Further information

* [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WMultiTextField.html);
* [SchemaDoc](http://bordertech.github.io/wcomponents/schema/multiTextField_xsd.html);
* [[List of WComponents]].
