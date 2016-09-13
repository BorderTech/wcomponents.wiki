WPasswordField is a component for creating a text input field with specific constraints for passwords. WPasswordField does not allow content to be sent from the server to the client.

<!-- TOC depthFrom:2 depthTo:3 withLinks:1 updateOnSave:0 orderedList:0 -->

- [HTML output](#html-output)
- [UI Properties](#ui-properties)
- [Related components](#related-components)
- [Further information](#further-information)

<!-- /TOC -->

## HTML output

A WPasswordField will output a HTML input element in the password state. This is an interactive, form bound control and therefore may not be used in any context where the content model forbids this content category.

If the readOnly property is set then the output will be a HTML span element placeholder with **no content**. You cannot send the value of a WPasswordField back to the user.

## UI Properties

WPasswordField supports the same UI properties as [[WTextField]] with the same results and appearance.

## Related components

  - [[WTextField]]
  - [[WComponent form controls]]

## Further information

  - [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WPasswordField.html);
  - [SchemaDoc](http://bordertech.github.io/wcomponents/schema/passwordField_xsd.html);
  - [HTML Specification](https://html.spec.whatwg.org/multipage/forms.html#the-input-element);
  - [[List of WComponents]].
