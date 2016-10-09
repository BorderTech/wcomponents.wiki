WEmailField is a component for creating a text input field with specific constraints for email addresses. When used within a user agent and platform which support alternate soft keyboards (such as tablets and smart phones) an email address optimised keyboard may be presented to the user.

For further information see [[WTextField]]; the remainder of this document is concerned with differences between WEmailField and [[WTextField]].

## HTML output

A WEmailField will output a [HTML input element](https://html.spec.whatwg.org/multipage/forms.html#the-input-element) in the email state. This is an interactive, form bound control and therefore may not be used in any context where the content model forbids this content category.

If the readOnly property is set then the output will be a [HTML `a` element](https://html.spec.whatwg.org/multipage/semantics.html#the-a-element) containing the text value of the component as a `mailto:` protocol link.

## UI Properties

WEmailField supports the same properties as [[WTextField]] except the [[pattern property|WTextField#the-pattern-property]] is not applied.

## Related components

  - [[WTextField]]
  - [[WComponent form controls]]

## Further information

  - [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WEmailField.html);
  - [HTML Specification](https://html.spec.whatwg.org/multipage/forms.html#the-input-element);
  - [[List of WComponents]].
