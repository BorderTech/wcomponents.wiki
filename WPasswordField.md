WPasswordField is a component for creating a text input field with specific constraints for passwords. WPasswordField does not allow content to be sent from the server to the client. For more information about the properties of WPasswordField see [[WTextField]].

## Contents

<!-- TOC depthFrom:2 depthTo:4 withLinks:1 updateOnSave:0 orderedList:0 -->

- [Contents](#contents)
- [Why use WPasswordField](#why-use-wpasswordfield)
- [Sample appearance](#sample-appearance)
- [Accessibility](#accessibility)
	- [Labeling a WPasswordField](#labeling-a-wpasswordfield)
	- [Password constraints](#password-constraints)
	- [Access Keys](#access-keys)
- [HTML output](#html-output)
- [UI Properties](#ui-properties)
	- [Read-only password fields](#read-only-password-fields)
- [Related components](#related-components)
- [Further information](#further-information)

<!-- /TOC -->

## Why use WPasswordField

WPasswordField should be used whenever an application requires a user to enter a password. An input element in a password state will generally obfuscate the content which, whilst not really providing any _real_ security, provides users with a _sense_ of security. Some of the usability problems inherent in obfuscated input are addressed in some modern browsers by providing a mechanism for a user to 'peek' at a password.

## Sample appearance

WPasswordField creates a simple text input control. When content is entered into the field it is _usually_ obfuscated.

  - WPasswordField in an editable state

    ![WPasswordField](img/WPasswordField.png)

  - WPasswordField in an editable state with entered content

    ![WPasswordField](img/WPasswordField-content.png)

## Accessibility

### Labeling a WPasswordField

All WPasswordFields in a UI must be associated with a label or otherwise have their usage and intent exposed to all users. This may be done using (in order of preference):

  - [[WLabel]] or by using the WPasswordField in a [[WFieldLayout]] (preferred) this is _required_ if the label must be visible in the UI; or
  - using the [[toolTip|WComponents toolTip property]] property if the label does not have to be visible in the UI; or
  - using the [[accessibleText|WComponents accessibleText property]] property.

When designing a UI containing a WPasswordField and a visible label the [[WLabel]] **must** be placed immediately **before** the WPasswordField. This is done automatically by [[WFieldLayout]].

A WPasswordField which is _not_ appropriately labelled may display an [[unlabelled control warning|unlabelled inputs]].

### Password constraints

If there are specific constraints on a password (for example a requirement for particular combinations of character types) then this constraint should _only_ be included in the [[WLabel]] (usually in the [[`hint`|WLabel#the-hint-property]]) for the WPasswordField in situations where the password is being set or reset. They **should not** be included as a matter of course when a WPasswordField is being used as part of a log-in scenario.

### Access Keys

A [[WLabel]] for a WPasswordField may be given an [[access key|Using access keys]] to provide rapid keyboard access.

## HTML output

A WPasswordField will output a [HTML input element in the password state](https://html.spec.whatwg.org/multipage/forms.html#password-state-(type=password)). This is an interactive, form bound control and therefore may not be used in any context where the content model [[forbids this content category|WComponent content models##components-which-must-not-include-interactive-controls]].

If the readOnly property is set then the output will be a HTML span element placeholder with **no content**. You cannot send the value of a WPasswordField back to the user.

## UI Properties

WPasswordField supports the same UI properties as [[WTextField]] with the same results and appearance except the [[`readOnly` property|WTextField#the-readonly-property]] will result in an empty HTML artefact as the password is **never** echoed back to the user.

### Read-only password fields

As a general rule of thumb a WPasswordField should **never** be output in a read-only state. The main exception to this is if the UI allows read-only fields to be made editable in which case it _could_ be appropriate to have the empty read-only artefact.

## Related components

  - [[WTextField]]
  - [[WComponent form controls]]

## Further information

  - [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WPasswordField.html);
  - [HTML Specification](https://html.spec.whatwg.org/multipage/forms.html#the-input-element);
  - [[List of WComponents]].
