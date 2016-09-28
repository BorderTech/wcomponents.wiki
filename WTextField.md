WTextField is a component for creating a text input field.

<!-- TOC depthFrom:2 depthTo:3 withLinks:1 updateOnSave:0 orderedList:0 -->

- [HTML output](#html-output)
- [Accessibility](#accessibility)
	- [Labeling a WTextField](#labeling-a-wtextfield)
	- [Access Keys](#access-keys)
- [UI Properties of WTextField](#ui-properties-of-wtextfield)
	- [The size property](#the-size-property)
	- [The maxLength property](#the-maxlength-property)
	- [The minLength property](#the-minlength-property)
	- [The disabled property](#the-disabled-property)
	- [The hidden property](#the-hidden-property)
	- [The readOnly property](#the-readonly-property)
	- [The required property](#the-required-property)
	- [The toolTip property](#the-tooltip-property)
	- [The pattern property](#the-pattern-property)
	- [The buttonId property](#the-buttonid-property)
	- [Default focus](#default-focus)
	- [The htmlClass property](#the-htmlclass-property)
- [Related components](#related-components)
- [Further information](#further-information)

<!-- /TOC -->

## HTML output

A WTextField will output a HTML input element in the text state. This is an interactive, form bound control and therefore may not be used in any context where the content model forbids this content category.

If the readOnly property is set then the output will be a HTML span element containing the text value of the component.

## Accessibility

### Labeling a WTextField

All WTextField in a UI must be associated with a label or otherwise have their usage and intent exposed to all users. This may be done using (in order of preference):

  - [[WLabel]] or by using the WTextField in a [[WFieldLayout]] (preferred) this is _required_ if the label must be visible in the UI; or
  - using the [[toolTip|WComponents toolTip property]] property if the label does not have to be visible in the UI; or
  - using the [[accessibleText|WComponents accessibleText property]] property.

When designing a UI containing a WTextField and a visible label the [[WLabel]] **must** be placed immediately **before** the WTextField. This is done automatically by [[WFieldLayout]].

A WTextField which is _not_ appropriately labelled may display an [[unlabelled control warning|unlabelled inputs]].

### Access Keys

A [[WLabel]] for a WTextField may be given an [[access key|Using Access Keys]] to provide rapid keyboard access.

## UI Properties of WTextField

The following are the properties of WTextField which are available for manipulation within an application and which have a UI or user input consequence.

### The size property

This property is used to set the size of the displayed text input. The size of a text input is this number in `rems` in the default fixed-width font of the user agent. This property has no default and if not specified the user agent will determine the width of the text field. In addition, this property is not enforced in read-only mode.

Setting `size` _may_ result in the input element not being able to be resized to fit its container on small viewports. In may cases it _may_ be more appropriate to use [[WField]] `setInputWidth(int)` to control the width of a WTextField.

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

See [[toolTip|WComponents toolTip property]]. This property may be used to create an accessible label equivalent for the component if the application design precludes the presentation of a visible label.

### The pattern property

The pattern property is used to indicate the format which the content of the field must meet. This is expressed as a JavaScript regular expression. If this property is set then there must be an indication what for required format is in a form which is available to and understandable by users; this indication may be included in the [[WLabel]] hint or the component's [[toolTip|WComponents toolTip property]]. Note that when [pattern](https://html.spec.whatwg.org/multipage/forms.html#the-pattern-attribute) is set the [[title|WComponents toolTip property]] has special semantics and is the 'preferred' means for exposing the natural language equivalent of the [pattern](https://html.spec.whatwg.org/multipage/forms.html#the-pattern-attribute):

> When an input element has a pattern attribute specified, authors should include a title attribute to give a description of the pattern. User agents may use the contents of this attribute, if it is present, when informing the user that the pattern is not matched, or at any other suitable time, such as in a tooltip or read out by assistive technology when the control gains focus.

### The buttonId property

This property is used to create a relationship between the WTextField and a [[WButton]] for controlling form submission when the user presses the `ENTER` key. This setting is not used if the WTextField is also an [[AJAX controller|WAjaxControl]].

### Default focus

A WTextField in an enabled, interactive state may be set as the default focus point for a page. If this is specified it **must** comply with accessibility principles regarding focus and not put users into a position where they may skip content required for full understanding of the current view.

### The htmlClass property

This property allows one or more values to be added to the component's input element (or wrapper element if in a read-only state). This can be used for fine-grain styling of specific components but should be used with care. For more information see [[WComponents HTML class property]].

## Related components

  - [[WComponent form controls]]
  - [[WDateField]]
  - [[WEmailField]]
  - [[WMultiTextField]]
  - [[WNumberField]]
  - [[WPartialDateField]]
  - [[WPasswordField]]
  - [[WPhoneNumberField]]
  - [[WTextArea]]

## Further information

  - [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WTextField.html);
  - [SchemaDoc](http://bordertech.github.io/wcomponents/schema/textField_xsd.html);
  - [HTML Specification](https://html.spec.whatwg.org/multipage/forms.html#the-input-element);
  - [[List of WComponents]].
