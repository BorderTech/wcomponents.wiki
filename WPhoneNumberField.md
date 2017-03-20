WPhoneNumberField is a component for creating a text input field with specific input type for telephone numbers.

## Contents

<!-- TOC depthFrom:2 depthTo:3 withLinks:1 updateOnSave:0 orderedList:0 -->

- [Contents](#contents)
- [Sample appearance](#sample-appearance)
- [Why use WPhoneNumberField](#why-use-wphonenumberfield)
- [WPhoneNumberField](#wphonenumberfield)
	- [Labeling a WPhoneNumberField](#labeling-a-wphonenumberfield)
- [HTML output](#html-output)
- [UI Properties](#ui-properties)
	- [The readOnly property](#the-readonly-property)
	- [Patterns](#patterns)
- [Testing](#testing)
- [Related components](#related-components)
- [Further information](#further-information)

<!-- /TOC -->

## Sample appearance

WPhoneNumberField (when not in a [read only](#the-readonly-property) state) outputs a [HTML INPUT element in the telephone state](https://html.spec.whatwg.org/multipage/forms.html#telephone-state-(type=tel)). The appearance of this is dependent on the user agent. The illustrations in this document were all created using Google Chrome on OS X.

  - a WPhoneNumberField with no input

  ![A typical WPhoneNumberField with no input](img/WPhoneNumberField.png)

  - a WPhoneNumberField with user input

  ![A typical WPhoneNumberField with user input](img/WPhoneNumberField-content.png)


## Why use WPhoneNumberField

WPhoneNumberField should be used whenever user input of a telephone number is required as it will provide users with soft keyboards the ability to use a phone number keyboard. When in the [readOnly state](#the-readonly-property) WPhoneNumberField will output a link which can invoke a soft phone if available or dial a mobile phone if allowed by the user.

## WPhoneNumberField

WEmailField enhances accessibility by providing phone number enhanced input where possible.

### Labeling a WPhoneNumberField

All WPhoneNumberFields in a UI must be associated with a label or otherwise have their usage and intent exposed to all users. This may be done using (in order of preference):

- [[WLabel]] or by using the WPhoneNumberField in a [[WFieldLayout]] (preferred) this is _required_ if the label must be visible in the UI; or
- using the [[toolTip|WComponents toolTip property]] property if the label does not have to be visible in the UI; or
- using the [[accessibleText|WComponents accessibleText property]] property.

When designing a UI containing a WPhoneNumberField and a visible label the [[WLabel]] **must** be placed immediately **before** the WPhoneNumberField. This is done automatically by [[WFieldLayout]].

A WPhoneNumberField which is _not_ appropriately labelled may display an [[unlabelled control warning|unlabelled inputs]].

## HTML output

A WPhoneNumberField will output a [HTML INPUT element in the telephone state](https://html.spec.whatwg.org/multipage/forms.html#telephone-state-(type=tel)). This is an interactive, form bound control and therefore may not be used in any context where the content model [forbids this content category|WComponent content models##components-which-must-not-include-interactive-controls]]. At the moment there is no validation or customization of input for WPhoneNumberField compared with [[WTextField]].

If the [`readOnly` state](#the-readonly-property) is set `true` then the output will be a [HTML `a` element](https://html.spec.whatwg.org/multipage/semantics.html#the-a-element) containing the text value of the component as a `tel:` protocol link (see [RFC3966](https://tools.ietf.org/html/rfc3966)).

## UI Properties

WPhoneNumberField supports the same properties as [[WTextField]] with the same results and appearance with the exception of the [[`readOnly` property|WTextField#the-readonly-property]]. It is also _recommended_ that the [[`pattern` property|WTextField#the-pattern-property]] is not used.

### The readOnly property

When in the readOnly state WPhoneNumberField will output a [HTML `a` element](https://html.spec.whatwg.org/multipage/semantics.html#the-a-element) which can invoke a soft phone if available or dial a mobile phone if allowed by the user.

  - a WPhoneNumberField with content in a read-only state

  ![A typical WPhoneNumberField in a readOnly state](img/WPhoneNumberField-ro.png)

### Patterns

WPhoneNumberField supports setting a pattern for input. It is **strongly** recommended that one does not attempt to set a pattern for phone number unless one has a limited (and non-international) audience for the application. Telephone number RegExps are not particularly complex but the lack of back-lookups in JavaScript regexps makes them mostly unworkable.

## Testing

WPhoneNumberField may be tested using the `com.github.bordertech.wcomponents.test.selenium.element.SeleniumWPhoneNumberFieldWebElement` extension of `org.openqa.selenium.WebElement`.

The best way to get a WEmailField from a test view is by using [[SeleniumWComponentsWebDriver]] which has a method `findWPhoneNumberField(By)`. This can be used in conjunction with `com.github.bordertech.wcomponents.test.selenium.ByLabel`, for example, to find a WPhoneNumberField using its label's text.

``` java
@Test
public void testFindByLabel() {
  SeleniumWComponentsWebDriver driver = getDriver();
  String labelText = "Phone";
  SeleniumWPhoneNumberFieldWebElement field = driver.findWPhoneNumberField(new ByLabel(labelText, false));
  Assert.assertNotNull("Unable to find phone number field by label text", field);
}
```

For more information on members provided by `SeleniumWWPhoneNumberFieldWebElement` see:

  - [[SeleniumWComponentInputWebElement]]; and
  - [[SeleniumWComponentWebElement]].

## Related components

  - [[WSuggestions]]
  - [[WTextField]]
  - [[WComponent form controls]]

## Further information

  - [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WPhoneNumberField.html);
  - [HTML Specification](https://html.spec.whatwg.org/multipage/forms.html#the-input-element);
  - [RFC3966 tel URI](https://tools.ietf.org/html/rfc3966)
  - [[List of WComponents]].
