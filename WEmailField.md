WEmailField is a component for creating a text input field with specific constraints for email addresses. When used within a user agent and platform which support alternate soft keyboards (such as tablets and smart phones) an email address optimised keyboard may be presented to the user.

For further information see [[WTextField]]; the remainder of this document is concerned with differences between WEmailField and [[WTextField]].

## Contents

<!-- TOC depthFrom:2 depthTo:4 withLinks:1 updateOnSave:0 orderedList:0 -->

- [Contents](#contents)
- [Sample appearance](#sample-appearance)
- [Why use WEmailField](#why-use-wemailfield)
- [Accessibility](#accessibility)
	- [Labeling a WEmailField](#labeling-a-wemailfield)
	- [Access Keys](#access-keys)
- [HTML output](#html-output)
- [UI Properties](#ui-properties)
	- [The Pattern property](#the-pattern-property)
	- [The readOnly property](#the-readonly-property)
- [Testing](#testing)
- [Related components](#related-components)
- [Further information](#further-information)

<!-- /TOC -->

## Sample appearance

WEmailField (when not in a [read only](#the-readonly-property) state) outputs a [HTML input element in the email state](https://html.spec.whatwg.org/multipage/forms.html#e-mail-state-(type=email)). The appearance of this is dependent on the user agent. The illustrations in this document were all created using Google Chrome on OS X.

  - a WEmailField with no input

  ![A typical WEmailField with no input](img/WEmailField.png)

  - a WEmailField with user input

  ![A typical WEmailField with user input](img/WEmailField-content.png)

## Why use WEmailField

WEmailField should always be used when the user input is expected to be an email address. WEmailField has inbuilt validation for email addresses which conforms to the [HTML specification](https://html.spec.whatwg.org/multipage/forms.html#valid-e-mail-address) (but does not guarantee the input _is_ an email address) and, perhaps more importantly, on mobile devices and other systems that provide soft input abilities a WEmailField will present the user with an email address optimised keyboard.

When in a [readOnly state](#the-readonly-property) WEmailField provides an email link.

## Accessibility

WEmailField enhances accessibility by providing email enhanced input where possible.

### Labeling a WEmailField

All WEmailFields in a UI must be associated with a label or otherwise have their usage and intent exposed to all users. This may be done using (in order of preference):

  - [[WLabel]] or by using the WEmailField in a [[WFieldLayout]] (preferred) this is _required_ if the label must be visible in the UI; or
  - using the [[toolTip|WComponents toolTip property]] property if the label does not have to be visible in the UI; or
  - using the [[accessibleText|WComponents accessibleText property]] property.

When designing a UI containing a WEmailField and a visible label the [[WLabel]] **must** be placed immediately **before** the WEmailField. This is done automatically by [[WFieldLayout]].

A WEmailField which is _not_ appropriately labelled may display an [[unlabelled control warning|unlabelled inputs]].

### Access Keys

A [[WLabel]] for a WEmailField may be given an [[access key|Using access keys]] to provide rapid keyboard access.

## HTML output

A WEmailField will output a [HTML input element](https://html.spec.whatwg.org/multipage/forms.html#the-input-element) in the email state. This is an interactive, form bound control and therefore may not be used in any context where the content model [[forbids this content category|WComponent content models##components-which-must-not-include-interactive-controls]].

If the readOnly property is set then the output will be a [HTML `a` element](https://html.spec.whatwg.org/multipage/semantics.html#the-a-element) containing the text value of the component as a `mailto:` protocol link.

## UI Properties

WEmailField supports the same properties as [[WTextField]] except where noted below.

### The Pattern property

The [[pattern property|WTextField#the-pattern-property]] is not applied. All WEmailFields implement a default pattern to determine if the entered content is likely to be an email address. This pattern is loosely based on common browser implementations of the [HTML specification for a valid email address](https://html.spec.whatwg.org/multipage/forms.html#valid-e-mail-address).

### The readOnly property

The readOnly property is applied as per WTextField but the rendered output is somewhat different. If the `readOnly` property is `true` and the WEmailField has content then the output will be a [HTML `a` element](https://html.spec.whatwg.org/multipage/semantics.html#the-a-element) containing the text value of the component as a `mailto:` protocol link.

  - a WEmailField with content in a read-only state

  ![A typical WEmailField in a readOnly state](img/WEmailField-ro.png)

## Testing

WEmailField may be tested using the `com.github.bordertech.wcomponents.test.selenium.element.SeleniumWEmailFieldWebElement` extension of `org.openqa.selenium.WebElement`.

The best way to get a WEmailField from a test view is by using [[SeleniumWComponentsWebDriver]] which has a method `findWEmailField(By)`. This can be used in conjunction with `com.github.bordertech.wcomponents.test.selenium.ByLabel`, for example, to find a WEmailField using its label's text.

``` java
@Test
public void testFindByLabel() {
  SeleniumWComponentsWebDriver driver = getDriver();
  String labelText = "Email address";
  SeleniumWEmailFieldWebElement field = driver.findWEmailField(new ByLabel(labelText, false));
  Assert.assertNotNull("Unable to find email field by label text", field);
}
```

For more information on members provided by `SeleniumWEmailFieldWebElement` see:

  - [[SeleniumWComponentInputWebElement]]; and
  - [[SeleniumWComponentWebElement]].

## Related components

  - [[WSuggestions]]
  - [[WTextField]]
  - [[WComponent form controls]]

## Further information

  - [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WEmailField.html);
  - [HTML Specification](https://html.spec.whatwg.org/multipage/forms.html#the-input-element);
  - [[List of WComponents]].
