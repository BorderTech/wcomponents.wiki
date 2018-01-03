WPhoneNumberField is a component for creating an input field with specific input type for telephone numbers.

For further information see [[WTextField]]; the remainder of this document is concerned with differences between WPhoneNumberField and [[WTextField]].

- [Why use WPhoneNumberField](#why-use-wphonenumberfield)
- [Accessibility](#accessibility)
- [Appearance](#appearance)
- [HTML output](#html-output)
- [Read only](#read-only)
- [Input pattern](#input-pattern)
- [Testing](#testing)
- [Related components](#related-components)
- [Further information](#further-information)

## Why use WPhoneNumberField

WPhoneNumberField should be used whenever user input of a telephone number is required as it will provide users with soft keyboards the ability to use a phone number keyboard. When in the [[read-only state|WTextField#read-only]] WPhoneNumberField will output a link which can invoke a soft phone if available or dial a mobile phone if allowed by the user.

## Accessibility

WPhoneNumberField enhances accessibility by providing phone number enhanced input where possible.

See [[accessibility notes of WTextField|WTextField#accessibility]] as they all apply to WPhoneNumberField.

## Appearance

The appearance of the WPhoneNumberField is dependent on the user agent. The illustrations in this document were all created using Google Chrome on OS X.

- a WPhoneNumberField with no input

  ![A typical WPhoneNumberField with no input](img/WPhoneNumberField.png)

- a WPhoneNumberField with user input

  ![A typical WPhoneNumberField with user input](img/WPhoneNumberField-content.png)

- a WPhoneNumberField with content in a read-only state

  ![A typical WPhoneNumberField in a readOnly state](img/WPhoneNumberField-ro.png)

## HTML output

A WPhoneNumberField (when not in a [[read-only|WTextField#read-only]] state) will output a wrapping a HTML [input] element in the [telephone state][type-tel]. This is an interactive, form bound control and therefore may not be used in any context where the content model [[forbids this content category|WComponent content models##components-which-must-not-include-interactive-controls]]. At the moment there is no validation or customisation of input for WPhoneNumberField compared with [[WTextField]].

If in a [read-only] state the output will be a [HTML a element][a] containing the text value of the component as a `tel:` protocol link (see [RFC3966]).

## Read only

See [[WTextField|WTextField#read-only]]. When in the readOnly state WPhoneNumberField will output a [HTML `a` element][a] which can invoke a soft phone if available or dial a mobile phone if allowed by the user.

- a WPhoneNumberField with content in a read-only state

  ![A typical WPhoneNumberField in a readOnly state](img/WPhoneNumberField-ro.png)

## Input pattern

WPhoneNumberField supports setting an input [[pattern|WtextField#input-pattern]]. It is **strongly** recommended that one does not attempt to set a pattern for phone number unless one has a limited (and non-international) audience for the application. Telephone number RegExps are not particularly complex but the lack of back-lookups in JavaScript regexs makes them mostly unworkable.

## Testing

WPhoneNumberField may be tested using the `com.github.bordertech.wcomponents.test.selenium.element.SeleniumWPhoneNumberFieldWebElement` extension of `org.openqa.selenium.WebElement`.

The best way to get a WEmailField from a test view is by using [[SeleniumWComponentsWebDriver]] which has a method `findWPhoneNumberField(By)`. This can be used in conjunction with `com.github.bordertech.wcomponents.test.selenium.ByLabel`, for example, to find a WPhoneNumberField using its label's text.

``` java
@Test
public void testFindByLabel() {
  SeleniumWComponentsWebDriver driver = getDriver();
  String labelText = "Phone";
  SeleniumWPhoneNumberFieldWebElement field =
    driver.findWPhoneNumberField(new ByLabel(labelText, false));
  Assert.assertNotNull("Unable to find phone number field by label text",
    field);
}
```

For more information on members provided by `SeleniumWWPhoneNumberFieldWebElement` see:

- [[SeleniumWComponentInputWebElement]]; and
- [[SeleniumWComponentWebElement]].

## Related components

- [[WTextField]]
- [[WSuggestions]]
- [[WComponent form controls]]

## Further information

- [JavaDoc];
- [HTML Specification][input];
- [RFC3966 tel URI]([RFC3966]
- [[List of WComponents]].

<!-- internal links -->
[read-only]: #read-only

<!-- external links -->
[a]: https://html.spec.whatwg.org/multipage/semantics.html#the-a-element
[input]: https://html.spec.whatwg.org/multipage/forms.html#the-input-element
[JavaDoc]: https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WPhoneNumberField.html
[RFC3966]: https://tools.ietf.org/html/rfc3966
[span]: https://html.spec.whatwg.org/multipage/text-level-semantics.html#the-span-element
[type-tel]: https://html.spec.whatwg.org/multipage/forms.html#telephone-state-(type=tel)
