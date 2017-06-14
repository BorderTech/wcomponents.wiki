WNumberField is a component for creating a number input field. When accessed from a user agent and platform which supports alternate soft keyboards (such as modern tablets or smart phones) the user will be presented with a keyboard optimised for numeric input. WNumberField also provides keyboard drivability in line with modern HTML5 implementations of number fields.

## Contents

<!-- TOC depthFrom:1 depthTo:3 withLinks:1 updateOnSave:0 orderedList:0 -->

  - [Contents](#contents)
  - [Sample appearance](#sample-appearance)
  - [Using WNumberField](#using-wnumberfield)
    - [When not to use](#when-not-to-use)
  - [Accessibility](#accessibility)
    - [Keyboard operation](#keyboard-operation)
    - [Labelling a WNumberField](#labelling-a-wnumberfield)
    - [Access Keys](#access-keys)
  - [HTML output](#html-output)
  - [UI Properties](#ui-properties)
    - [The min property](#the-min-property)
    - [The max property](#the-max-property)
    - [The step property](#the-step-property)
    - [The decimals property](#the-decimals-property)
    - [The disabled property](#the-disabled-property)
    - [The hidden property](#the-hidden-property)
    - [The readOnly property](#the-readonly-property)
    - [The required property](#the-required-property)
    - [The toolTip property](#the-tooltip-property)
    - [The defaultSubmitButton](#the-defaultsubmitbutton)
    - [Default focus](#default-focus)
    - [The htmlClass property](#the-htmlclass-property)
  - [Non-numeric input](#non-numeric-input)
  - [Related components](#related-components)
  - [Further information](#further-information)

<!-- /TOC -->

## Sample appearance

WNumberField (when not in a [read only](#the-readonly-property) state) outputs a [HTML input element in the number state](https://html.spec.whatwg.org/multipage/forms.html#number-state-(type=number)). The appearance of this is dependent on the user agent. The illustrations in this document were all created using Google Chrome v53.x on OS X.

![A typical WNumberField](img/WNumberField.png)

## Using WNumberField

WNumber field should be used when the input is a number and when it makes some sense to use a spinbox to change the value of the number. For example, if one wanted to obtain a year based on the current year and within a small finite range (for example the year of expiry for a credit card), then a WNumberField would be appropriate. In the case of credit card expiry one could set the initial value and min to the current year and max to current year + 10.

### When not to use

- Australian postcode is **not** a number;
- an ABN is **not** a number;
- a credit card number (or segment thereof) is **not** a number.

WNumberField is to be used for input which represent numbers, but **not** for inputs which represent number-like values which are not strict numbers. It would not be appropriate, for example, to use a WNumberField for an Australian ABN or Postcode. For more clarification see the [note on the specification](https://html.spec.whatwg.org/multipage/forms.html#number-state-(type=number)):

> The type=number state is not appropriate for input that happens to only consist of numbers but isn't strictly speaking a number. For example, it would be inappropriate for credit card numbers or US postal codes. A simple way of determining whether to use type=number is to consider whether it would make sense for the input control to have a spinbox interface (e.g. with "up" and "down" arrows). Getting a credit card number wrong by 1 in the last digit isn't a minor mistake, it's as wrong as getting every digit incorrect. So it would not make sense for the user to select a credit card number using "up" and "down" buttons. When a spinbox interface is not appropriate, type=text is probably the right choice (possibly with a pattern attribute).

## Accessibility

### Keyboard operation

When a WNumberField is active the following keystrokes will change the current value:

- `ARROW UP` will increase the value by one step unless that step would cause the value to be greater than the max value; and
- `ARROW DOWN` will decrease the value by one step unless that step would cause the value to be less than the min value.

Remember: if [the step property](#the-step-property) is not specified it is deemed to be `1` (integer one) as per the [HTML 5 specification](https://html.spec.whatwg.org/multipage/forms.html#number-state-(type=number).

The following value changes may occur when the `ARROW UP` or `ARROW DOWN` key is pressed:

- if the value of the field is below `min` then the value will be set to `min`;
- if the value of the field is above `max` then the value will be set to `max`;

The following value changes may occur when the `ARROW UP` key is pressed:

- if the field is empty or it has non-numeric content then the value will be set to:
  - the value of the `min` attribute if it is set to a value greater than or equal to zero; or
  - one step above zero if `step` is specified; or
  - the value 1 if it is not above the value specified by `max`; otherwise
  - the value of `max`.
- if the field is suffering from a step mismatch the value will be increased to remove the step mismatch unless the subsequent value will be above `max` in which case the value will be set to `max`.

The following value changes may occur when the `ARROW DOWN` key is pressed:

- if the field is empty or non-numeric then the value will be set to:
  - the value of the `min` attribute if it is set to a value greater than or equal to zero; or
  - one step below zero if `step` is specified; or
  - the value -1 if it is not above the value specified by `max`; otherwise
  - the value of `max`.
- if the field is suffering from a step mismatch the value will be decreased to remove the step mismatch unless the subsequent value will be below `min` in which case the value will be set to `min`.

### Labelling a WNumberField

All WNumberField in a UI must be associated with a label. This may be done using:

- [[WLabel]] (preferred) this is required if the label must be visible in the UI; or
- using the [[toolTip|WComponents toolTip property]] property if the label does not have to be visible in the UI; or
- using the [[accessibleText|WComponents accessibleText property]] property of WNumberField.

The [[WLabel]] should be added to the UI before the WNumberField. The best way to add a WNumberField and its [[WLabel]] to a UI is to add it to a [[WFieldLayout]].

A WNumberField which is _not_ appropriately labelled may display an [[unlabelled control warning|unlabelled inputs]].

### Access Keys

A [[WLabel]] for a WNumberField may be given an [[access key|Using access keys]] to provide rapid keyboard access.

## HTML output

A WNumberField will output a HTML input element in the number state. This is an interactive, form bound control and therefore may not be used in any context where the content model [[forbids this content category|WComponent content models##components-which-must-not-include-interactive-controls]].

![An editable WNumberField](img/WNumberField.png)

When a WNumberField is in a read-only state the output is a span element containing the value of the field (if any).

![A read only WNumberField](img/WNumberField-ro.png)

## UI Properties

The following are the properties of WNumberField which are available for manipulation within an application and which have a UI or user input consequence.

### The min property

This property sets the minimum acceptable value for the number field. If not specified the default is determined by the user agent and differs greatly in all user agents currently implementing this input type. **Note** that some browsers which support the number state do not correctly enforce a `min` of 0.  If `min` and [`max`](#the-max-property) are both specified, and in capable user agents, the width of the input box is determined by that which has the greater absolute value.

### The max property

This property sets the maximum acceptable value for the number field. If not specified the default is determined by the user agent and differs greatly in all user agents currently implementing this input type. If [`min`](#the-min-property) and `max` are both specified, and in capable user agents, the width of the input box is determined by that which has the greater absolute value.

![A WNumberField with width set by min and/or max](img/WNumberField-minmax.png)

### The step property

This property sets allowed increments for acceptable values between `min` and `max` and the increment through which entries will step when using the inputs native controls. This is supported on the client in HTML5 capable user agents. If this property is not specified the default is 1.

#### Maintaining step and min specification compliance

The `step` property can be a decimal float (for example 0.1) but only if `min` is specified and is also a decimal. However, if `min` is not specified, or if `min` is an integer, then step must be an integer. To work with this WComponents will attempt to set min and step to support both as float if either is defined as a float such that:

- if `step` is not defined do nothing;
- if `step` is 0 or 1 then do not add a step attribute to the output and let `min` be `min`;
- if `min` is a float and `step` is a float do nothing;
- if `min` is an integer (N) and `step` is a float then set `min` to float value N.0;
- if `min` is a float then let `step` be as defined;
- if `min` is not defined and `step` is a float then set step to the **nearest integer value to `step`**;
- if `min` is not defined and `step` is defined but not a float then let step be step;

#### Step mismatch

A WNumberField can have its value set to any number by the user. If this number is not a valid `step` increment above the `min` value then the field is suffering from a step mismatch. In this case the user agent _may_ (note: not must) round the number to the nearest value not suffering from a step mismatch. If there are two such values then choosing the one closest to positive infinity.
This means that the user agent may choose to change the value entered by the user. This is analogous to a text field amending user input when it reaches its maxLength.

### The decimals property

This sets the number of decimal places to show when the input is loaded. Not yet implemented in the client.

### The disabled property

A WNumberField may be disabled on page load. When disabled the WNumberField will not respond to user input or interaction.

This property may be used in conjunction with [[WSubordinateControl]] controls to enable or disable content without making another server call.

![A WNumberField in the disabled state](img/WNumberField-disabled.png)

### The hidden property

A WNumberField may be hidden on page load. When hidden the WNumberField is not available to any compliant user agent. It is present in the source and is not obscured in any way. This property is determined by a [[WSubordinateControl]]. When a WNumberField is hidden a [[WLabel]] associated with it is also hidden.

### The readOnly property

The readOnly property changes the output rendering of the WNumberField so that it appears as text output of the value of the control (converted to a predetermined human readable, unambiguous date format). The control is not able to be interacted with by the user and does not return any value back to the application.

A WNumberField in a readOnly state may be the target of a [[WSubordinateControl]] or [[WAjaxControl]]. If it is the target of an AJAX action its state may be changed to remove the readOnly setting.

![A read only WNumberField](img/WNumberField-ro.png)

### The required property

This property marks a WNumberField as being a mandatory field in the UI using the required attribute. The [[WLabel]] for the component is also decorated with a visual indicator that the component is mandatory. It should be noted however that if the required property is specified and the value 0 (numeric zero) lies within the bounds of `min` and `max` then 0 is considered to be valid input and the constraint of the `required` property will be met. A WNumberField will only fail mandatory field validation if it does not have _any_ numeric input.

### The toolTip property

See [[toolTip|WComponents toolTip property]]. This property may be used to create an accessible label equivalent for the component if the application design precludes the presentation of a visible label.

### The defaultSubmitButton

This property is used to create a relationship between the WNumberField and a [[WButton]] for controlling form submission when the user presses the `ENTER` key.  This is discussed in more detail in [[Implicit form submission]].

This setting is not used if the WNumberField is in a [`readOnly` state](#the-readonly-property) or is also an [[AJAX controller|WAjaxControl]].

### Default focus

A WNumberField in an enabled, interactive state may be set as the default focus point for a page. If this is specified it **must** comply with accessibility principles regarding focus and not put users into a position where they may skip content required for full understanding of the current view. See [[Setting focus]] for more information.

### The htmlClass property

This property allows one or more values to be added to the component's input element (or wrapper element if in a read-only state). This can be used for fine-grain styling of specific components but should be used with care. For more information see [[WComponents HTML class property]].

## Non-numeric input

Many modern user agents do not allow users to enter non-numeric characters into a number field. Some of those that do allow non-numeric input automatically clear that input when the user leaves the field. For primitive user agents which do not support the number state of a HTML input element a validation error will be created for any WNumberField which has non-numeric input.

## Related components

- [[WComponent form controls]]
- [[WDateField]]
- [[WEmailField]]
- [[WPartialDateField]]
- [[WPasswordField]]
- [[WPhoneNumberField]]
- [[WTextField]]

## Further information

- [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WNumberField.html);
- [HTML Specification](https://html.spec.whatwg.org/multipage/forms.html#the-input-element);
- [[List of WComponents]].
