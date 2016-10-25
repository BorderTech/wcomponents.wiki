WMultiTextField is a component for creating a multi-input tool from a sequence of single line text fields.

<!-- TOC depthFrom:2 depthTo:3 withLinks:1 updateOnSave:0 orderedList:0 -->

- [Sample appearance](#sample-appearance)
- [Why use WMultiTextField](#why-use-wmultitextfield)
- [Accessibility](#accessibility)
	- [Keyboard operation](#keyboard-operation)
	- [Labeling a WMultiTextField](#labeling-a-wmultitextfield)
- [HTML output](#html-output)
- [UI Properties](#ui-properties)
	- [The min property](#the-min-property)
	- [The max property](#the-max-property)
	- [The size property](#the-size-property)
	- [The maxLength property](#the-maxlength-property)
	- [The disabled property](#the-disabled-property)
	- [The hidden property](#the-hidden-property)
	- [The readOnly property](#the-readonly-property)
	- [The toolTip property](#the-tooltip-property)
	- [The required property](#the-required-property)
- [Related components](#related-components)
- [Further information](#further-information)

<!-- /TOC -->

## Sample appearance

WMultiTextField looks like a normal text input element followed by a button to add another option. When more than one option is entered the appearance is a vertical list of input elements and all but the first are followed by a button to remove the selection.

![Sample WMultiTextField with no values](img/WMultiTextField-novalues.png)

![Sample WMultiTextField with values](img/WMultiTextField.png)

## Why use WMultiTextField

WMultiTextField allows the collection of a list of user-entered free-text values. This differs from a multi-line text input (such as [[WTextArea]]) in that the values are discrete and do not rely on any attempt to parse a block of text into discrete values.

### When not to use

The value(s) added to a WMultiTextField are not guaranteed to retain their order therefore WMultiTextField should not be used if the order of the values added is important. The user interactions of WMultiTextField do not conform with any common paradigm therefore it may be better to use a group of individual [[WTextField]] components than a single WMultiTextField for some simple use-cases.

## Accessibility

### Keyboard operation

Each text input and the add/remove buttons in WMultiTextField are currently individual controls accessed using the TAB key. This is an unfortunate state of affairs as it leads to excessive key presses when navigating through the control. This is currently under investigation but it may be difficult to group the controls and allow `ARROW` navigation due to the lack of a standard WAI-ARIA construct for this type of group.

All operations (add, remove, update) are available from a standard keyboard.

### Labeling a WMultiTextField

All WMultiTextField in a UI must be associated with a label. This may be done using:

- [[WLabel]] (preferred) this is required if the label must be visible in the UI; or
- using the [[toolTip|WComponents toolTip property]] property if the label does not have to be visible in the UI; or
- using the [[accessibleText|WComponents accessibleText property]] property of WMultiTextField.

When designing a UI containing a WMultiTextField the [[WLabel]] **must** be placed immediately **above** the control unless the control is in a [[WFieldLayout]] with layout `FLAT` in which case it should be immediately **before** the control.

A WMultiTextField which is _not_ appropriately labelled may display an [[unlabelled control warning|unlabelled inputs]].

## HTML output

WMultiTextField outputs a [HTML fieldset element](https://html.spec.whatwg.org/multipage/forms.html#the-fieldset-element). The <a href="https://html.spec.whatwg.org/multipage/forms.html#text-(type=text)-state-and-search-state-(type=search)">text input elements</a> are then placed inside this fieldset. WMultiTextField outputs non-phrasing content and form-related interactive content and must not be used in any context which forbids these content categories. The [[WLabel]] (or content of the [`toolTip` property](#the-tooltip-property)) for a WMultiTextField is output as the fieldset's [legend element](https://html.spec.whatwg.org/multipage/forms.html#the-legend-element).

## UI Properties

The following are the properties of WMultiTextField which are available for manipulation within an application and which have a UI or interaction consequence.

### The min property

This property is an integer and is used to set a minimum number of unique values which should be entered if any value is entered. It should not be specified as 1; if the component must have a value entered then the required property should be used, if the component is optional and the minimum number of entries, if any are made, is 1 then setting the min property is superfluous and merely adds unnecessary testing overhead. If this property is set then the minimum number of values which are to be entered should be indicated in the [[WLabel]] for the component.

#### min does not imply mandatory

Setting a `min` will not automatically make the component mandatory. The `min` is validated only if the user has made at least one entry. To make a component mandatory use the `required` property. These properties may be used in conjunction to enforce a required minimum number of entries by the user.

**Note** that multiple occurrences of the same string are treated as separate values for determining whether `min` has been reached. This _may_ be considered a bug but no-one has complained yet.

### The max property

This property is an integer and is used to set a maximum number of unique values which may be entered. If this property is set then an indication of the maximum number of allowed entries should be given to the user within the associated [[WLabel]].

**Note** that multiple occurrences of the same string are treated as separate values for determining whether `max` has been reached. This _may_ be considered a bug but no-one has complained yet.

### The size property

This property is used to set the size (width) of the displayed text inputs. The actual width is determined by the user agent based on this property. This property has no default and if not specified the user agent will determine the width of the text field. This property is not enforced in [read-only mode](#the-readonly-property).

![Sample WMultiTextField with size set](img/WMultiTextField-width.png)

### The maxLength property

This property is an Integer value which indicates the maximum number of characters which can be entered into the input fields in WMultiTextField. When this value is reached the input will not accept any further characters until at least one character is deleted. This is based on characters, not on bytes, and is character set dependent.

### The disabled property

A WMultiTextField may be disabled on page load. When disabled the WMultiTextField will not respond to user input or interaction and all text fields will be disabled. This property may be used in conjunction with [[WSubordinateControl]] controls to enable or disable content without making another server call.

![Sample disabled WMultiTextField with values](img/WMultiTextField-disabled.png)

### The hidden property

A WMultiTextField may be hidden on page load. When hidden the WMultiTextField is not available to any compliant user agent. It is present in the source and is not obscured in any way. This property is determined by a [[WSubordinateControl]]. When a WMultiTextField is hidden a [[WLabel]] associated with it is also hidden.

### The readOnly property

The `readOnly` property changes the output rendering of the WMultiTextField so that it appears as a text representation of the control. The control is not able to be interacted with by the user and does not return any value back to the application. Only those values which were entered according to the last submitted state of the control are output in `readOnly` mode.

A WMultiTextField in a readOnly state may be the target of a [[WSubordinateControl]] or [[WAjaxControl]]. If it is the target of an AJAX action its state may be changed to remove the readOnly setting.

![Sample read-only WMultiTextField with values](img/WMultiTextField-readonly.png)

### The toolTip property

See [[toolTip|WComponents toolTip property]]. This property may be used to create an accessible label equivalent for the component if the application design precludes the presentation of a visible label.

### The required property

This property marks a WMultiTextField as being a mandatory field in the UI. The [[WLabel]] for the component is also decorated with a visual indicator that the component is mandatory. When a WMultiTextField is marked as mandatory no individual input is mandatory. Mandatory indicates that at least one value must be entered.

## Related components

- [[WComponent form controls]]
- [[WTextField]]

## Further information

- [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WMultiTextField.html);
- [[List of WComponents]].
