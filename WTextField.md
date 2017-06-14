WTextField is a component for creating a text input control.

## Contents

<!-- TOC depthFrom:2 depthTo:3 withLinks:1 updateOnSave:0 orderedList:0 -->

- [Contents](#contents)
- [Sample appearance](#sample-appearance)
- [Why use WTextField](#why-use-wtextfield)
	- [When not to use](#when-not-to-use)
- [Accessibility](#accessibility)
	- [Labeling a WTextField](#labeling-a-wtextfield)
	- [Access Keys](#access-keys)
- [Creating a WTextField](#creating-a-wtextfield)
- [HTML output](#html-output)
- [UI Properties of WTextField](#ui-properties-of-wtextfield)
	- [The columns property](#the-columns-property)
	- [The maxLength property](#the-maxlength-property)
	- [The minLength property](#the-minlength-property)
	- [The disabled property](#the-disabled-property)
	- [The hidden property](#the-hidden-property)
	- [The readOnly property](#the-readonly-property)
	- [The required property](#the-required-property)
	- [The toolTip property](#the-tooltip-property)
	- [The pattern property](#the-pattern-property)
	- [The placeholder property](#the-placeholder-property)
	- [The defaultSubmitButton](#the-defaultsubmitbutton)
	- [Default focus](#default-focus)
	- [The htmlClass property](#the-htmlclass-property)
- [Suggestions](#suggestions)
- [Testing](#testing)
- [Related components](#related-components)
- [Further information](#further-information)

<!-- /TOC -->

## Sample appearance

WTextField (when not in a [read only](#the-readonly-property) state) outputs a [HTML input element in the text state](https://html.spec.whatwg.org/multipage/forms.html#text-(type=text)-state-and-search-state-(type=search)). The appearance of this is dependent on the user agent. The illustrations in this document were all created using Google Chrome on OS X.

  - a WTextField with no input

  ![A typical WTextField with no input](img/WTextField.png)

  - a WTextField with user input

  ![A typical WTextField with user input](img/WTextField-content.png)

Illustrations showing other states and properties are included in the description of the particular property.

## Why use WTextField

WTextField is intended to acquire user input of a single line of text. It is possibly the most common input control used in web applications. WTextField can be used to acquire constrained input such as numbers or email addresses but the special use input controls, such as [[WNumberField]] or [[WEmailField]] are _usually_ a better tool for these purposes.

WTextField should be used for number-like input which is not [[appropriate for a WNumberField|WNumberField#when-not-to-use]].

### When not to use

It _may_ be more appropriate to use an alternate input tool under the following circumstances:

  - if the input is a date use [[WDateField]];
  - if the input is an email address use [[WEmailField]]
  - if the input is numeric it _may_ be better to use [[WNumberField]];
  - if the input is a telephone number use [[WPhoneNumberField]];
  - if the input may contain multiple lines or rich text use [[WTextArea]];
  - if the input is to be constrained to a set of known values then use a [[selection component|WComponent form controls#selection-components]]

## Accessibility

### Labeling a WTextField

All WTextField in a UI must be associated with a label or otherwise have their usage and intent exposed to all users. This may be done using (in order of preference):

  - [[WLabel]] or by using the WTextField in a [[WFieldLayout]] (preferred) this is _required_ if the label must be visible in the UI; or
  - using the [[toolTip|WComponents toolTip property]] property if the label does not have to be visible in the UI; or
  - using the [[accessibleText|WComponents accessibleText property]] property.

When designing a UI containing a WTextField and a visible label the [[WLabel]] **must** be placed immediately **before** the WTextField. This is done automatically by [[WFieldLayout]].

A WTextField which is _not_ appropriately labelled may display an [[unlabelled control warning|unlabelled inputs]]. A [placeholder](#the-placeholder-property) **is not** an appropriate replacement or stand-in for a [[label|WLabel]].

### Access Keys

A [[WLabel]] for a WTextField may be given an [[access key|Using access keys]] to provide rapid keyboard access.

## Creating a WTextField

WTextField has a single constructor. No default value can be set at this time.

``` java
WTextField wtf = new WTextField();
```

## HTML output

A WTextField will output a [HTML input element in the text state](https://html.spec.whatwg.org/multipage/forms.html#text-(type=text)-state-and-search-state-(type=search)). This is an interactive, form bound control and therefore may not be used in any context where the content model [[forbids this content category|WComponent content models#components-which-must-not-include-interactive-controls]].

If the readOnly property is set then the output will be a HTML span element containing the text value of the component.

## UI Properties of WTextField

The following are the properties of WTextField which are available for manipulation within an application and which have a UI or user input consequence. Many of these properties are also implemented by [[WEmailField]], [[WPasswordField]] and [[WPhoneNumberField]]. The documentation for those components will indicate which (if any) are not applied or differ from the information below. For this section only all references to WTextField may apply to each of those other WComponents.

### The columns property

This property is used to set a _suggestion_ for the width of the displayed text input control. The size of a text input is normally this number in `rems` in the default fixed-width font of the user agent but may vary. This property has no default and if not specified the user agent will determine the width of the text field. This property is not enforced in read-only mode.

Setting `size` _may_ result in the input element not being able to be resized to fit its container on small viewports. In may cases it _may_ be more appropriate to use [[WField `setInputWidth(int)`|WField#the-inputwidth-property]] to control the width of a WTextField.

``` java
// given WTextField wtf
// set the width of the field to 3
wtf.setColumns(3);
```

  - A WTextField with columns set to 3

  ![A WTextField with columns set to 3](img/WTextField-columns.png)


This property is ignored if the WTextField is in a [readOnly state](#the-readonly-property).

### The maxLength property

This property is an Integer value which indicates the maximum number of characters which can be entered into the WTextField. When this value is reached the input will not accept any further characters until at least one character is deleted. This is based on characters, not on bytes, and is character set dependent.

This property is ignored if the WTextField is in a [readOnly state](#the-readonly-property).

``` java
// given WTextField wtf
// set the maximum input length to 200 chars
wtf.setMaxLength(200);
```

### The minLength property

This property is an Integer value which indicates the minimum number of characters which should be entered into the WTextField if any input is added at all. This is based on characters, not on bytes, and is character set dependent.

This property is ignored if the WTextField is in a [readOnly state](#the-readonly-property).

``` java
// given WTextField wtf
// set the minimum input length to 10 chars
wtf.setMinLength(10);
```

#### minLength does not imply mandatory

Setting a minLength will not automatically make the WTextField mandatory. The minLength is validated only if the WTextField has user input. To make a WTextField mandatory use the required property. These properties may be used in conjunction to enforce a required minimum content input by the user.

``` java
// given WTextField wtf
// set the minimum input length to 10 chars
// and make the field mandatory
wtf.setMinLength(10);
wtf.setMandatory(true);
```

### The disabled property

A WTextField may be disabled on page load. When disabled the WTextField will not respond to user input or interaction.

This property may be used in conjunction with [[WSubordinateControl]] controls to enable or disable content without making another server call.

  - a disabled WTextField with no input

  ![A disabled WTextField with no input](img/WTextField-disabled.png)

  - a disabled WTextField with content

  ![A disabled WTextField with content](img/WTextField-disabled-content.png)

This property is ignored if the WTextField is in a [readOnly state](#the-readonly-property).

``` java
// given WTextField wtf
// make it disabled
wtf.setDisabled(true);
```

### The hidden property

A WTextField may be hidden on page load. When hidden the WTextField is not available to any compliant user agent. It is present in the source and is not obscured in any way. This property is determined by a [[WSubordinateControl]]. When a WTextField is hidden a [[WLabel]] associated with it is also hidden.

### The readOnly property

The readOnly property changes the output rendering of the WTextField so that it appears as text output of the value of the control. The control is not able to be interacted with by the user and does not return any value back to the application. A WTextField in a readOnly state may be the target of a [[WSubordinateControl]] or [[WAjaxControl]]. If it is the target of an AJAX action its state may be changed to remove the readOnly setting.

  - a read-only WTextField with content

  ![A read-only WTextField with content](img/WTextField-ro.png)

**NOTE** that it is **not** necessary to set the placeholder of a [mandatory](#the-required-property) WTextField. If a placeholder is set on a [mandatory](#the-required-property) WTextField the specified placeholder will be used in preference to the default ("required") placeholder.

``` java
// Create WTextField wtf which is to be read-only
// and have specified content as per illustration:
WTextField wtf = new WTextField();
wtf.setText("Initial value");
wtf.setReadOnly(true);
```

### The required property

This property marks a WTextField as being a mandatory field in the UI using the required attribute. Its accessors are `setMandatory(boolean)` and `getMandatory()`. The [[WLabel]] for the component is also decorated with a visual indicator that the component is mandatory. If the WTextField does not have a [placeholder](#the-placeholder-property) set then it will have a default placeholder (this defaults to the word "required").

  - a mandatory WTextField with no content

  ![A mandatory WTextField with no content](img/WTextField-mandatory.png)

``` java
// given WTextField wtf
// make the field mandatory
wtf.setMandatory(true);
```

### The toolTip property

See [[toolTip|WComponents toolTip property]]. This property may be used to create an accessible label equivalent for the component if the application design precludes the presentation of a visible label.

  - a WTextField with a toolTip

  ![A WTextField with a toolTip](img/WTextField-tooltip.png)

``` java
// given WTextField wtf
// to set the toolTip
wtf.setToolTip("this is a toolTip");
```

This property is ignored if the WTextField is in a [readOnly state](#the-readonly-property).

### The pattern property

The pattern property is used to indicate the format which the content of the field must meet. This is expressed as a JavaScript regular expression. If this property is set then there must be an indication what for required format is in a form which is available to and understandable by users; this indication may be included in the [[WLabel]] hint or the component's [[toolTip|WComponents toolTip property]]. Note that when [pattern](https://html.spec.whatwg.org/multipage/forms.html#the-pattern-attribute) is set the [[title|WComponents toolTip property]] has special semantics and is the 'preferred' means for exposing the natural language equivalent of the [pattern](https://html.spec.whatwg.org/multipage/forms.html#the-pattern-attribute):

> When an input element has a pattern attribute specified, authors should include a title attribute to give a description of the pattern. User agents may use the contents of this attribute, if it is present, when informing the user that the pattern is not matched, or at any other suitable time, such as in a tooltip or read out by assistive technology when the control gains focus.

This property is ignored if the WTextField is in a [readOnly state](#the-readonly-property).

### The placeholder property

This property sets a "placeholder" in an empty instance of an editable WTextField.

One should **note** that the placeholder is

  - not visible in all browsers;
  - is not visible if the WTextField contains _any_ input; and
  - **must not** be used as a replacement for a [label](#labeling-a-wtextfield).

Illustrated below is a sample of a WTextField with placeholder and no content.

![A WTextField with placeholder and no content](img/WTextField-placeholder.png)

``` java
// given WTextField wtf
// to set the placeholder
wtf.setPlaceholder("type here");
```

This property is ignored if the WTextField is in a [readOnly state](#the-readonly-property).

### The defaultSubmitButton

This property is used to create a relationship between the WTextField and a [[WButton]] for controlling form submission when the user presses the `ENTER` key. The accessors for this property are `setDefaultSubmitButton(WButton)` and `getDefaultSubmitButton()`. This is discussed in more detail in [[Implicit form submission]].

``` java
// given WTextField wtf and WButton defaultSubmitButton
wtf.setDefaultSubmitButton(defaultSubmitButton);
```

This property is ignored if the WTextField is in a [readOnly state](#the-readonly-property) or is a trigger for a [[WAjaxControl]].

### Default focus

A WTextField in an enabled, interactive state may be set as the default focus point for a page. If this is specified it **must** comply with accessibility principles regarding focus and not put users into a position where they may skip content required for full understanding of the current view. See [[Setting focus]] for more information.

This property is ignored if the WTextField is in a [readOnly state](#the-readonly-property).

### The htmlClass property

This property allows one or more values to be added to the component's input element (or wrapper element if in a read-only state). This can be used for fine-grain styling of specific components but should be used with care. For more information see [[WComponents HTML class property]].

## Suggestions

WTextField, [[WPhoneNumberField]] and [[WEmailField]] (not in a [readOnly state](#the-readonly-property)) may be made to have a combo-box-like nature by associating them with a [[WSuggestions]].

``` java
// given WTextField wtf and WSuggestions sugg:
// to set the suggestions
wtf.setSuggestions(sugg);

// to get suggestions for wtf e.g. to check if the
// value is one of the suggestions
WSuggestions sugg = wtf.getSuggestions();
```

## Testing

WTextField may be tested using the `com.github.bordertech.wcomponents.test.selenium.element.SeleniumWTextFieldWebElement` extension of `org.openqa.selenium.WebElement`.

The best way to get a WTextField from a test view is by using [[SeleniumWComponentsWebDriver]] which has a method `findWTextField(By)`. This can be used in conjunction with `com.github.bordertech.wcomponents.test.selenium.ByLabel`, for example, to find a WTextField using its label's text.

``` java
@Test
public void testFindByLabel() {
  SeleniumWComponentsWebDriver driver = getDriver();
  String labelText = "Enter destination";
  SeleniumWTextFieldWebElement field = driver.findWTextField(new ByLabel(labelText, false));
  Assert.assertNotNull("Unable to find text field by label text", field);
}
```

For more information on members provided by `SeleniumWTextFieldWebElement` see:

  - [[SeleniumWComponentInputWebElement]]; and
  - [[SeleniumWComponentWebElement]].

## Related components

  - [[WComponent form controls]]
  - [[WDateField]]
  - [[WEmailField]]
  - [[WMultiTextField]]
  - [[WNumberField]]
  - [[WPartialDateField]]
  - [[WPasswordField]]
  - [[WPhoneNumberField]]
  - [[WSuggestions]]
  - [[WTextArea]]

## Further information

  - [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WTextField.html);
  - [HTML Specification](https://html.spec.whatwg.org/multipage/forms.html#the-input-element);
  - [[List of WComponents]].
