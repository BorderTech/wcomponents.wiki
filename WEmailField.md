WEmailField is a component for creating a text input field with specific constraints for email addresses. When used within a user agent and platform which support alternate soft keyboards (such as tablets and smart phones) an email address optimised keyboard may be presented to the user.

For further information see [[WTextField]]; the remainder of this document is concerned with differences between WEmailField and [[WTextField]].

## Contents

<!-- TOC depthFrom:2 depthTo:4 withLinks:1 updateOnSave:0 orderedList:0 -->

- [Why use WEmailField](#why-use-wemailfield)
- [Accessibility](#accessibility)
- [HTML output](#html-output)
- [Sample appearance](#sample-appearance)
- [Input pattern](#input-pattern)
- [Read-only](#read-only)
- [Testing](#testing)
- [Related components](#related-components)
- [Further information](#further-information)

<!-- /TOC -->

## Why use WEmailField

WEmailField should always be used when the user input is expected to be an email address. WEmailField has inbuilt [validation for email addresses][pattern] and, perhaps more importantly, on mobile devices and other systems that provide soft input abilities a WEmailField will present the user with an email address optimized keyboard.

When in a [[read-only state|WTextField#read-only]] WEmailField provides an email link.

## Accessibility

See [[accessibility notes of WTextField|WTextField#accessibility]] as they all apply to WEmailField.

## HTML output

A WEmailField will output a HTML [input] element in the email state wrapped in a HTML [span] element. This contains an interactive, form bound control and therefore may not be used in any context where the content model [[forbids this content category|WComponent content models##components-which-must-not-include-interactive-controls]].

When in a [[read-only state|WTextField#read-only]] the output will be a [HTML a element][a] containing the text value of the component as a `mailto:` protocol link.

## Sample appearance

WEmailField (when not in a [read-only state][read-only]) outputs a  [HTML input element in the email state][type-attr]. The appearance of this is dependent on the user agent. The illustrations in this document were all created using Google Chrome on OS X.

- a WEmailField with no input

  ![A typical WEmailField with no input](img/WEmailField.png)

- a WEmailField with user input

  ![A typical WEmailField with user input](img/WEmailField-content.png)


## Input pattern

The [[pattern property|WTextField#input-pattern]] is not applied in WEmailField. All WEmailFields implement a default pattern to determine if the entered content is _likely_ to be an email address. This pattern is loosely based on common browser implementations of the [HTML specification for a valid email address][email].

## Read-only

See [[WTextField|WTextField#read-only]].

If the WEmailField has content and is in a read-only state then the output will be a [HTML a element][a] containing the text value of the component as a `mailto:` protocol link.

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
  SeleniumWEmailFieldWebElement field = driver.findWEmailField(
    new ByLabel(labelText, false));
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

- [JavaDoc];
- [HTML Specification][input];
- [[List of WComponents]].

<!-- internal links -->
[pattern]: #input-patterns
[read-only]: #read-only

<!-- external links -->
[a]: https://html.spec.whatwg.org/multipage/semantics.html#the-a-element
[email]: https://html.spec.whatwg.org/multipage/forms.html#valid-e-mail-address
[input]: https://html.spec.whatwg.org/multipage/forms.html#the-input-element
[JavaDoc]: https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WEmailField.html
[span]: https://html.spec.whatwg.org/multipage/semantics.html#the-span-element
[type-attr]: https://html.spec.whatwg.org/multipage/forms.html#e-mail-state-(type=email)
