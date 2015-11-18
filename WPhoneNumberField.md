WPhoneNumberField is a component for creating a text input field with specific input type for telephone numbers.

## HTML output

A WPhoneNumberField will output a HTML INPUT element in the telephone state. This is an interactive, form bound control and therefore may not be used in any context where the content model forbids this content category. At the moment there is no client side checking or customization of input for WPhoneNumberField compared with [[WTextField]].

If the `readOnly` property is set then the output will be a HTML a element containing the text value of the component as a tel: protocol link.

## UI Properties

WPhoneNumberField supports the same properties as [[WTextField]] with the same results and appearance.

## Related components

* [[WTextField]]
* [[WComponent form controls]]

## Further information

* [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WPhoneNumberField.html);
* [SchemaDoc](http://bordertech.github.io/wcomponents/schema/phoneNumberField_xsd.html);
* [HTML Specification](https://html.spec.whatwg.org/multipage/forms.html#the-input-element);
* [[List of WComponents]].
