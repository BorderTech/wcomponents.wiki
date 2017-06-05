SeleniumWComponentInputWebElement extends [[SeleniumWComponentWebElement]] to provide common means for testing [[simple Input controls|WComponent form controls#wcomponents-which-output-labelable-elements]] in WComponents such as [[WCheckBox]], [[WRadioButton]], or [[WTextField]].

## Added functionality

SeleniumWComponentInputWebElement overrides some members of [[SeleniumWComponentWebElement]] or `org.openqa.selenium.WebElement` and provides the following extra functionality:

  - `String getValue()`
  - `boolean isReadOnly()`

From v1.4 onwards `SeleniumWComponentInputWebElement` also provides:

  - `boolean isMandatory()`;
  - `WebElement getInputField()` provides direct access to the wrapped HTML input element's `WebElement` (if not in a read-only state);
  - `boolean isCombo()` which returns `true` if the component is associated with a [[WSuggestions]] (currently [[WSuggestions]] applies only to a [[WTextField]], [[WEmailField]] or [[WPhoneNumberField]]);
  - `WebElement getSuggestionList()` provides access to the `WebElement` representation of a suggestion list when a component is associated with a [[WSuggestions]].

## Input WComponents

The [[Input WComponents|WComponent form controls#wcomponents-which-output-labelable-elements]] which may be tested using `SeleniumWComponentInputWebElement` have an extension of this class to implement specific functionality. The documentation of this is in the `Testing` section of the individual component's wiki page (w.i.p.):

- [[WCheckBox]]
- [[WEmailField]]
- [[WMultiSelect|WSingleSelect]] (v1.4 onwards)
- [[WPhoneNumberField]]
- [[WNumberField]] (v1.4 onwards)
- [[WRadioButton]]
- [[WSingleSelect]] (v1.4 onwards)
- [[WTextArea]]
- [[WTextField]]

## Related components

- [[SeleniumWComponentsWebDriver]]
- [[SeleniumWComponentWebElement]]
- [[SeleniumGroupInputWebElement]]
- [[SeleniumCheckableGroupInputWebElement]]

## Further information

- [[Testing]]
