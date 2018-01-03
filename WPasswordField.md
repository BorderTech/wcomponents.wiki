WPasswordField is a component for creating an input field with specific constraints for passwords. WPasswordField does not allow content to be sent from the server to the client.

For further information see [[WTextField]]; the remainder of this document is concerned with differences between WPasswordField and [[WTextField]].

- [Why use WPasswordField](#why-use-wpasswordfield)
- [Accessibility](#accessibility)
  - [Password constraints](#password-constraints)
- [Sample appearance](#sample-appearance)
- [HTML output](#html-output)
- [Read only](#read-only)
- [Related components](#related-components)
- [Further information](#further-information)

## Why use WPasswordField

WPasswordField should be used whenever an application requires a user to enter a password. An input element in a password state will generally obfuscate the content which, whilst not really providing any _real_ security, provides users with a _sense_ of security. Some of the usability problems inherent in obfuscated input are addressed in some modern browsers by providing a mechanism for a user to 'peek' at a password.

## Accessibility

See [[accessibility notes of WTextField|WTextField#accessibility]] as they all apply to WPasswordField.

### Password constraints

If there are specific constraints on a password (for example a requirement for particular combinations of character types) then this constraint should _only_ be included in the [[WLabel]] (usually in a [[hint|WLabel#hints]]) for the WPasswordField in situations where the password is being set or reset. They **should not** be included as a matter of course when a WPasswordField is being used as part of a log-in scenario.

If password contraints are implemented using an [[input pattern|WTextField#input-pattern]] a human-readable version of the constraint must be included in the [[toolTip|WComponents toolTip property]].

## Sample appearance

WPasswordField creates a simple text input control. When content is entered into the field it is _usually_ obfuscated.

- WPasswordField in an editable state

  ![WPasswordField](img/WPasswordField.png)

- WPasswordField in an editable state with entered content

  ![WPasswordField](img/WPasswordField-content.png)

## HTML output

A WPasswordField will output a [span] wrapping a HTML [input] element in the [password state][type-password]. This is an interactive, form bound control and therefore may not be used in any context where the content model [[forbids this content category|WComponent content models##components-which-must-not-include-interactive-controls]].

When in a [[read-only state|WTextField#read-only]] the output will be a HTML [span] element placeholder with **no content**: the application cannot send the value of a WPasswordField back to the user.

## Read only

When in a [[read-only state|WTextField#read-only]] a WPasswordField is merely an empty [span] element as the application cannot send the value of a WPasswordField back to the user. A WPasswordField should **rarely** be output in a [[read-only state|WTextField#read-only]]. The main exception to this is if the UI allows read-only fields to be made editable using an [[Action]] triggered by a [[WAjaxControl]]; in which case it _may_ be appropriate to have the empty read-only artefact.

## Related components

- [[WTextField]]
- [[WComponent form controls]]

## Further information

- [JavaDoc];
- [HTML Specification][input];
- [[List of WComponents]].

<!-- external links -->
[input]: https://html.spec.whatwg.org/multipage/forms.html#the-input-element
[JavaDoc]: https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WPasswordField.html
[span]: https://html.spec.whatwg.org/multipage/text-level-semantics.html#the-span-element
[type-password]: https://html.spec.whatwg.org/multipage/forms.html#password-state-(type=password)
