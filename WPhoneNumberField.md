WPhoneNumberField is a component for creating a text input field with specific input type for telephone numbers.
<!-- TOC depthFrom:2 depthTo:3 withLinks:1 updateOnSave:0 orderedList:0 -->

- [When to use](#when-to-use)
- [HTML output](#html-output)
- [UI Properties](#ui-properties)
	- [Patterns](#patterns)
- [Related components](#related-components)
- [Further information](#further-information)

<!-- /TOC -->

## When to use

WPhoneNumberField should be used whenever user input of a telephone number is required as it will provide users with soft keyboards the ability to use a phone number keyboard. When read-only the field will output a link which can invoke a soft phone if available or dial a mobile phone if allowed by the user.

## HTML output

A WPhoneNumberField will output a HTML INPUT element in the telephone state. This is an interactive, form bound control and therefore may not be used in any context where the content model forbids this content category. At the moment there is no client side checking or customization of input for WPhoneNumberField compared with [[WTextField]].

If the `readOnly` property is set then the output will be a [HTML `a` element](https://html.spec.whatwg.org/multipage/semantics.html#the-a-element) containing the text value of the component as a `tel:` protocol link (see [RFC3966](https://tools.ietf.org/html/rfc3966)).

## UI Properties

WPhoneNumberField supports the same properties as [[WTextField]] with the same results and appearance.

### Patterns

WPhoneNumberField supports setting a pattern for input. It is **strongly** recommended that one does not attempt to set a pattern for phone number unless one has a limited (and non-international) audience for the application. Telephone number RegExps are not particularly complex but the lack of back-lookups in JavaScript regexps makes them mostly unworkable.

## Related components

  - [[WTextField]]
  - [[WComponent form controls]]

## Further information

  - [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WPhoneNumberField.html);
  - [HTML Specification](https://html.spec.whatwg.org/multipage/forms.html#the-input-element);
  - [RFC3966 tel URI](https://tools.ietf.org/html/rfc3966)
  - [[List of WComponents]].
