WDateField is a component for creating a date input field.

## HTML output

If the user agent supports HTML inputs of type date then the native date control will be used but it will have a HTML div element wrapper.

Otherwise a WDateField will output a HTML div element which includes a HTML input element in the text state and a button element. IUnder some use scenarios it may contain transient list artefact comprising a HTML ul element with one or more child li elements. These elements are flow (not phrasing) and include interactive, form bound controls and therefore may not be used in any context where the content model forbids this content category and cannot be used in any component which has a content model of phrase content.

If the `readOnly` property is set then the output will be a HTML time element containing the text value of the component.

##Supported date formats

If the user agent supports input elements in the date state then the date format is determined by the user agent and is normally locale aware.

If the user agent does not support the date state then the formats for Date entry and display are dependent on the language being used and dates are displayed in the unambiguous format dd MON yyyy. In English entry formats for full dates are:

* d M yy,
* M d yy,
* d M yyyy,
* M d yyyy,
* d MON yy,
* d MON yyyy,
* dd MON yy,
* dd MON yyyy,
* dMyy,
* ddMMyyyy,
* ddMMyy,
* ddMMyyyy,
* dMONyy,
* dMONyyyy,
* yyyy-MM-dd,
* yyyyMMdd,
* d/M/yy,
* d/M/yyyy,
* M/d/yy,
* M/d/yyyy,
* MMddyy,
* MMddyyyy,
* Mdyy,
* Mdyyyy

## UI Properties

The following are the properties of WDateField which are available for manipulation within an application and which have a UI or user input consequence.

### The date property

This property is used to set the WDateField's visible value when the page loads.

### The min property

This property is used to set the earliest date which is acceptable if any date is entered by the user. If this property is set then this minimum date should be indicated in the [[WLabel]] for the component.

#### min does not imply mandatory
Setting a min will not automatically make the component mandatory. The min is validated only if the user has entered a date. To make a component mandatory use the required property. These properties may be used in conjunction to enforce a required minimum date entry by the user.

### The max property

This property is used to set the latest acceptable date which can be entered as a valid date. If set then the maximum date should be indicated to the user within the [[WLabel]] for the WDateField.

### The disabled property

A WDateField may be disabled on page load. When disabled the WDateField will not respond to user input or interaction.

This property may be used in conjunction with [[WSubordinateControl]] controls to enable or disable content without making another server call.

### The hidden property

A WDateField may be hidden on page load. When hidden the WDateField is not available to any compliant user agent. It is present in the source and is not obscured in any way. This property is determined by a [[WSubordinateControl]]. When a WDateField is hidden a [[WLabel]] associated with it is also hidden.

### The readOnly property

The readOnly property changes the output rendering of the WDateField so that it appears as text output of the value of the control (converted to a predetermined human readable, unambiguous date format). The control is not able to be interacted with by the user and does not return any value back to the application.

A WDateField in a `readOnly` state may be the target of a [[WSubordinateControl]] or [[WAjaxControl]] If it is the target of an AJAX action its state may be changed to remove the `readOnly` setting.

### The required property

This property marks a WDateField as being a mandatory field in the UI. The [[WLabel]] for the component is also decorated with a visual indicator that the component is mandatory.

### The toolTip property

The toolTip property is an optional piece of text which can be used to provide a title attribute to the WDateField's output element. This is then exposed in some user agents as a hover-effect "tool tip". This property may be used to create an accessible label equivalent for the component if the application design precludes the presentation of a visible label.

### The buttonId property

This property is used to create a relationship between the WDateField and a [[WButton]] for controlling form submission when the user presses the `ENTER` key. This setting is not used if the WDateField is also a [[WAjaxControl]].

## Related components

* [[WPartialDateField]]
* [[WComponent form controls]]

## Further information

* [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WDateField.html);
* [JSDoc](http://bordertech.github.io/wcomponents/jsdoc/module-wc_ui_dateField.html);
* [SchemaDoc](http://bordertech.github.io/wcomponents/schema/dateField_xsd.html);
* [HTML Specification](https://html.spec.whatwg.org/multipage/forms.html#the-input-element);
* [[List of WComponents]].
