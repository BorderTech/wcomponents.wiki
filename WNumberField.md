WNumberField is a component for creating a number input field. When accessed from a user agent and platform which supports alternate soft keyboards (such as modern tablets or smart phones) the user will be presented with a keyboard optimised for numeric input. WNumberField also provides keyboard drivability in line with modern HTML5 implementations of number fields.

## HTML output

A WNumberField will output a HTML input element in the number state. This is an interactive, form bound control and therefore may not be used in any context where the content model forbids this content category.

## UI Properties

WNumberField supports the same properties as [[WTextField]] with the same results and appearance with the following exception:

* `size` is not supported;
* `maxLength` is not supported.

### The required property

The required property behaves exactly as it does for [[WTextField]]. It should be noted however that if the required property is specified and the value 0 (numeric zero) lies within the bounds of `min` and `max` then 0 is considered to be valid input and the constraint of the `required` property will be met. A WNumberField will only fail mandatory field validation if it does not have any input.

### The min property

This property sets the minimum acceptable value for the number field. This is supported on the client in HTML5 capable user agents. If not specified the default is determined by the user agent and differs greatly in all user agents currently implementing this input type.

### The max property

This property sets the maximum acceptable value for the number field. This is supported on the client in HTML5 capable user agents. If not specified the default is determined by the user agent and differs greatly in all user agents currently implementing this input type.

### The step property

This property sets allowed increments for acceptable values between `min` and `max` and the increment through which entries will step when using the inputs native controls. This is supported on the client in HTML5 capable user agents. If this property is not specified the default is 1.

#### maintaining step and min specification compliance

The `step` property can be a decimal float (for example 0.1) but only if `min` is specified and is also a decimal. However, if `min` is not specified, or if `min` is an integer, then step must be an integer. To work with this WComponents will attempt to set min and step to support both as float if either is defined as a float such that:

* if `step` is not defined do nothing;
* if `step` is 0 or 1 then do not add a step attribute to the output and let `min` be `min`;
* if `min` is a float and `step` is a float do nothing;
* if `min` is an integer (N) and `step` is a float then set `min` to float value N.0;
* if `min` is a float then let `step` be as defined;
* if `min` is not defined and `step` is a float then set step to the **nearest integer value to `step`**;
* if `min` is not defined and `step` is defined but not a float then let step be step;

#### Step mismatch
A WNumberField can have its value set to any number by the user. If this number is not a valid `step` increment above the `min` value then the field is suffering from a step mismatch. In this case the user agent _may_ (note: not must) round the number to the nearest value not suffering from a step mismatch. If there are two such values then choosing the one closest to positive infinity.
This means that the user agent may choose to change the value entered by the user. This is analogous to a text field amending user input when it reaches its maxLength.

### the decimals property

This sets the number of decimal places to show when the input is loaded. Not yet implemented in the client.

## Keyboard driving a WNumberField

When a WNumberField is active the following keystrokes will change the current value:

* `ARROW UP` will increase the value by one step unless that step would cause the value to be greater than the max value; and
* `ARROW DOWN` will decrease the value by one step unless that step would cause the value to be less than the min value.

Remember: if the step property is not specified it is deemed to be 1 (integer one) as per the HTML 5 specification.

The following value changes may occur when the `ARROW UP` or `ARROW DOWN` key is pressed:

* if the value of the field is below `min` then the value will be set to `min`;
* if the value of the field is above `max` then the value will be set to `max`;

The following value changes may occur when the `ARROW UP` key is pressed:

* if the field is empty or it has non-numeric content then the value will be set to:
  * the value of the `min` attribute if it is set to a value greater than or equal to zero; or
  * one step above zero if `step` is specified; or
  * the value 1 if it is not above the value specified by `max`; otherwise
  * the value of `max`.
* if the field is suffering from a step mismatch the value will be increased to remove the step mismatch unless the subsequent value will be above `max` in which case the value will be set to `max`.

The following value changes may occur when the `ARROW DOWN` key is pressed:

* if the field is empty or non-numeric then the value will be set to:
  * the value of the `min` attribute if it is set to a value greater than or equal to zero; or
  * one step below zero if `step` is specified; or
  * the value -1 if it is not above the value specified by `max`; otherwise
  * the value of `max`.
* if the field is suffering from a step mismatch the value will be decreased to remove the step mismatch unless the subsequent value will be below `min` in which case the value will be set to `min`.

## Non-numeric input

Many modern user agents do not allow users to enter non-numeric characters into a number field. Some of those that do allow non-numeric input automatically clear that input when the user leaves the field. For primitive user agents which do not support the number state of a HTML input element a validation error will be created for any WNumberField which has non-numeric input.

## Related components

* [[WComponent form controls]]
* [[WDateField]]
* [[WEmailField]]
* [[WPartialDateField]]
* [[WPasswordField]]
* [[WPhoneNumberField]]
* [[WTextField]]

## Further information

* [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WNumberField.html);
* [SchemaDoc](http://bordertech.github.io/wcomponents/schema/numberField_xsd.html);
* [HTML Specification](https://html.spec.whatwg.org/multipage/forms.html#the-input-element);
* [[List of WComponents]].
