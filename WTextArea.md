WTextArea is a component for creating a multi-line text input field. It has an option to use a rich-text (actually HTML) input which for convenience we will refer to as "rich-text mode".

## Contents

<!-- TOC depthFrom:2 depthTo:6 withLinks:1 updateOnSave:1 orderedList:0 -->

- [Contents](#contents)
- [Why use WTextArea](#why-use-wtextarea)
	- [Creating a WTextArea](#creating-a-wtextarea)
	- [Using Rich Text](#using-rich-text)
- [Accessibility](#accessibility)
	- [Labeling a WTextArea](#labeling-a-wtextarea)
	- [Access Keys](#access-keys)
- [HTML output](#html-output)
	- [Text mode](#text-mode)
	- [Rich text mode](#rich-text-mode)
- [UI Properties](#ui-properties)
	- [The maxLength property](#the-maxlength-property)
		- [The characters remaining ticker](#the-characters-remaining-ticker)
	- [The minLength property](#the-minlength-property)
		- [minLength does not imply mandatory](#minlength-does-not-imply-mandatory)
	- [The rows property](#the-rows-property)
	- [The cols property](#the-cols-property)
	- [User override of rows and cols](#user-override-of-rows-and-cols)
	- [The richText property](#the-richtext-property)
	- [The readOnly property](#the-readonly-property)
	- [The disabled property](#the-disabled-property)
	- [The hidden property](#the-hidden-property)
	- [The required property](#the-required-property)
	- [The toolTip property](#the-tooltip-property)
	- [The placeholder property](#the-placeholder-property)
	- [Default focus](#default-focus)
	- [The htmlClass property](#the-htmlclass-property)
- [Testing](#testing)
	- [Known errors](#known-errors)
- [Related components](#related-components)
- [Further information](#further-information)

<!-- /TOC -->

## Why use WTextArea

For most purposes WTextArea is a simple multi-line text input control. It has options to set upper and lower limits on the content entered into it along with default validation rules. The content entered in to WTextArea retains its white-space, unlike [[WTextField]] for example.

### Creating a WTextArea

WTextArea has a simple constructor.

```java
WTextArea textarea = new WTextArea();
```

WTextArea must always be labelled in an accessible manner. This is easiest to do by adding the WTextArea to a [[WField]].

``` java
// given WFieldLayout layout and WTextArea textarea
layout.addField("Enter details", textarea);
// ...
// alternately the label for the WTextArea could be a WLabel
WLabel taLabel = new WLabel(LABEL_STRING, textarea);
// ...
// or the WLabel may not be explicitly associated with the WTextArea
// if both are being added via WFieldLayout
taLabel = new WLabel(LABEL_STRING);
// ...
layout.addField(taLabel, textarea);
```

For more information about alternative ways to ensure a WTextArea is accessible see [Labeling a WTextArea](#labeling-a-wtextarea).

### Using Rich Text

WTextArea has an option to output a rich-text (actually HTML) input using [tinyMCE](https://www.tinymce.com/).

``` java
WTextArea taRichText = new WTextArea();
// turn on rich-text
taRichText.setRichTextArea(true);
```
When in rich-text mode any input from the user is sanitized using [[HtmlSanitizerUtil]] and a rather strict default policy.

When in read-only mode the WTextArea outputs unescaped XHTML as part of its payload. To provide a performant mechanism to improve output safety WTextArea provides a mechanism to use [[HtmlSanitizerUtil]] to sanitize content in the output stream. For more details see [[HtmlSanitizerUtil]]. The default for sanitization was changed from false to true in v1.4.

``` java
WTextArea taRichText = new WTextArea();
// turn on rich-text
taRichText.setRichTextArea(true);

// Turns off output sanitization. This may be considered harmful.
taRichText.setSanitizeOnOutput(false);
```

## Accessibility

### Labeling a WTextArea

All WTextAreas in a UI must be associated with a label or otherwise have their usage and intent exposed to all users. This may be done using (in order of preference):

  - [[WLabel]] or by using the WTextArea in a [[WFieldLayout]] (preferred) this is _required_ if the label must be visible in the UI; or
  - using the [[toolTip|WComponents toolTip property]] property if the label does not have to be visible in the UI; or
  - using the [[accessibleText|WComponents accessibleText property]] property.

When designing a UI containing a WTextArea and a visible label the [[WLabel]] **must** be placed immediately **before** the WTextArea. This is done automatically by [[WField]].

A WTextArea which is _not_ appropriately labelled may display an [[unlabelled control warning|unlabelled inputs]].

### Access Keys

A [[WLabel]] for a WTextArea may be given an [[access key|Using access keys]] to provide rapid keyboard access.

## HTML output

### Text mode

When interactive but not in rich-text mode a WTextArea will output a [HTML textarea element](https://html.spec.whatwg.org/multipage/forms.html#the-textarea-element) (and optionally a [HTML output element](https://html.spec.whatwg.org/multipage/forms.html#the-output-element)). This is an interactive, form bound control and therefore may not be used in any context where the content model forbids this content category.

![example WTextArea](img/WTextArea.png)

If the [[`readOnly` property|WTextField#the-readonly-property]] is set then the output depend on the setting of the richText property and is discussed [below](#the-readonly-property).

![example WTextArea in read-only mode](img/WTextArea-readonly.png)

### Rich text mode

If the WTextArea is in rich text mode it will output an application which includes non-phrasing content and form-bound content and therefore may not be used in any context where the content model forbids this content category. The Rich-text control is implemented using [tinyMCE](https://www.tinymce.com/).

When in read-only mode a rich-text WTextArea will output a div element and the HTML content of that WTextArea. The HTML content is not escaped but _may_ be sanitized.

## UI Properties

The following are the properties of WTextArea which are available for manipulation within an application and which have a UI or user input consequence.

### The maxLength property

The `maxLength` property indicates the maximum number of characters which are acceptable in the WTextArea. A user may enter more than the `maxLength` number of characters. This is to allow users to enter or paste a large amount of text (possibly from an existing, external source) and then edit it down to fit.

The characters remaining ticker will show the `maxLength` minus the currently entered characters but does not count multi-byte or multi-char characters as multiple characters. When the user has entered more than `maxLength` characters the counter will display a negative number and the WTextArea may be placed in an invalid state but the user will still be able to enter further text.

This property is ignored if the WTextArea is in a [`readOnly` state](#the-readonly-property).

``` java
// given WTextArea wta
// set the maximum input length to 1000 chars
wta.setMaxLength(1000);
```

#### The characters remaining ticker

The characters remaining ticker is a usability enhancement for text-mode WTextArea with [`maxLength`](#the-maxlength-property) set. It provides the user with feedback of how many characters remain within the allowed [`maxLength`](#the-maxlength-property). This is a guide only as it reports keyboard characters and does not take into account any keyboard character in the content which may be HTML escaped (such as &lt; or &amp;). The characters remaining ticker is incompatible with [`richText`](#the-richtext-property).

![example WTextArea showing characters remaining](img/WTextArea-ticker.png)

### The minLength property

This property is an Integer value which indicates the minimum number of characters which should be entered into the WTextArea if any input is added at all. This is based on characters, not on bytes, and is character set dependent.

This property is ignored if the WTextArea is in a [`readOnly` state](#the-readonly-property).

``` java
// given WTextArea wta
// set the minimum input length to 10 chars
wta.setMinLength(10);
```

#### minLength does not imply mandatory

Setting a `minLength` will not automatically make the WTextArea mandatory. The `minLength` is validated only if the WTextArea has user input. To make a WTextArea mandatory use the `required` property. These properties may be used in conjunction to enforce a required minimum content input by the user.

``` java
// given WTextArea wta
// set the minimum input length to 10 chars
wta.setMinLength(10);
wta.setMandatory(true);
```

### The rows property

This is used to set the vertical size of the HTML textarea to this number of visible rows. If this property is not specified the height of the textarea will be determined by the user agent.

![example WTextArea with rows set](img/WTextArea-rows.png)

This property is ignored if the WTextArea is in a [`readOnly` state](#the-readonly-property) or in [rich-text mode](#the-richtext-property).

``` java
// given WTextArea wta
wta.setRows(10);
```

### The cols property

This is used to set the vertical size of the HTML textarea to this number of visible 'columns'. This is not implemented in [rich-text mode](#the-richtext-property).

Whilst seemingly analogous to the [[WTextField]] size property user-agents use fundamentally different techniques to calculate the size of the replaced UI widget for both of these element types and they are not the same. A [[WTextField]] with a `size` of 30, for example, will not necessarily be the same width as a WTextArea with a `cols` of 30.

If this property is not specified the height of the textarea will be determined by the user agent. This property may be over-ridden if the WTextArea is added to a [[WFieldLayout]] by setting the [[WField's `inputWidth` property|WField#the-inputwidth-property]]. The maximum width of a WTextArea is determined by its containing element but may be overridden by the `cols` property if the containing element has automatic width (such as a cell in a horizontal [[FlowLayout|WPanel FlowLayout]]).

Setting `cols` _may_ result in the textarea not being able to be resized to fit its container on small viewports. In may cases it _may_ be more appropriate to use [[WField]] `setInputWidth(int)` to control the width of a WTextArea.

![example WTextArea with cols set](img/WTextArea-cols.png)

This property is ignored if the WTextArea is in a [`readOnly` state](#the-readonly-property) or in [rich-text mode](#the-richtext-property).

``` java
// given WTextArea wta
wta.setCols(40);
```

### User override of rows and cols

Most modern browsers allow the user to resize textareas. This size is not retained between page loads and is a convenience for users. It is **not** able to be disabled in WTextArea as it is considered an accessibillity feature of textarea.

### The richText property

This is used to indicate that the WTextArea should provide a means for the user to input HTML content. The default implementation uses [tinyMCE](https://www.tinymce.com). The global [tinyMCE](https://www.tinymce.com) configuration is set in XSLT in the template found in `wc.ui.root.n.tinyMCEConfig.xsl` (which may be overridden per theme) but individual instances of WTextArea may have their own configuration.

![example rich-text mode WTextArea](img/WTextArea-richtext.png)

### The readOnly property

The `readOnly` property changes the output rendering of the WTextArea but this output is also altered by the `richText` property:

  - when in text mode the output is a [HTML span element](https://html.spec.whatwg.org/multipage/semantics.html#the-span-element) which holds simple text and _may_ retain white-space in the content;

  ![example text mode WTextArea in read-only mode](img/WTextArea-readonly.png)

  - when in rich text mode the output is a HTML div element which holds the HTML equivalent (possibly sanitized) of the WTextArea content.

  ![example rich-text mode WTextArea in read-only mode](img/WTextArea-richtext-ro.png)

A WTextArea in a `readOnly` state may be the target of a [[WSubordinateControl]] or [[WAjaxControl]]. If it is the target of an AJAX action its state may be changed to remove the `readOnly` setting.

``` java
// given WTextArea wta
wta.setReadOnly(true);
```

### The disabled property

A WTextArea may be disabled on page load. When disabled the WTextArea will not respond to user input or interaction.

This property may be used in conjunction with [[WSubordinateControl]] controls to enable or disable content without making another server call.

This property is ignored if the WTextArea is in a [readOnly state](#the-readonly-property).

``` java
// given WTextArea wta
// make it disabled
wta.setDisabled(true);
```

### The hidden property

A WTextArea may be hidden on page load. When hidden the WTextArea is not available to any compliant user agent. It is present in the source and is not obscured in any way. This property is determined by a [[WSubordinateControl]]. When a WTextArea is hidden any [[WLabel]] associated with it is also hidden.

### The required property

This property marks a WTextArea as being a mandatory field in the UI using the required attribute. Its accessors are `setMandatory(boolean)` and `getMandatory()`. The [[WLabel]] for the component is also decorated with a visual indicator that the component is mandatory. If the WTextArea does not have a [placeholder](#the-placeholder-property) set then it will have a default placeholder (this defaults to the word "required").

``` java
// given WTextArea wta
// make the field mandatory
wta.setMandatory(true);
```

### The toolTip property

See [[toolTip|WComponents toolTip property]]. This property may be used to create an accessible label equivalent for the component if the application design precludes the presentation of a visible label.

``` java
// given WTextField wta
// to set the toolTip
wta.setToolTip("this is a toolTip");
```

This property is ignored if the WTextField is in a [readOnly state](#the-readonly-property).

### The placeholder property

This property sets a "placeholder" in an empty instance of an editable WTextArea.

One should **note** that the placeholder is

  - not visible in all browsers;
  - is not visible if the WTextArea contains _any_ input; and
  - **must not** be used as a replacement for a [label](#labeling-a-wtextarea).

``` java
// given WTextArea wta
// to set the placeholder
wta.setPlaceholder("type here");
```

This property is ignored if the WTextArea is in a [readOnly state](#the-readonly-property).

### Default focus

A WTextArea in an enabled, interactive state may be set as the default focus point for a page. If this is specified it **must** comply with accessibility principles regarding focus and not put users into a position where they may skip content required for full understanding of the current view. This property will probably be ignored if the WTextArea is in [rich-text mode](#the-richtext-property). A WTextArea in a [readOnly state](#the-readonly-property) must not be set as the default focus point as it will not be focusable. See [[Setting focus]] for more information.

### The htmlClass property

This property allows one or more values to be added to the component's textarea element (or wrapper element if in a read-only state). This can be used for fine-grain styling of specific components but should be used with care. For more information see [[WComponents HTML class property]].

The values added using this property will **probably** be ignored if the WTextArea is in [rich-text mode](#the-richtext-property).

## Testing

WTextArea may be tested using the `com.github.bordertech.wcomponents.test.selenium.element.SeleniumWTextAreaWebElement` extension of `org.openqa.selenium.WebElement`.

The best way to get a WTextArea from a test view is by using [[SeleniumWComponentsWebDriver]] which has a method `findWTextArea(By)`. This can be used in conjunction with `com.github.bordertech.wcomponents.test.selenium.ByLabel`, for example, to find a WTextArea using its label's text.

``` java
@Test
public void testFindByLabel() {
  SeleniumWComponentsWebDriver driver = getDriver();
  String labelText = "Provide details";
  SeleniumWTextAreaWebElement field =
    driver.findWTextArea(new ByLabel(labelText, false));
  Assert.assertNotNull("Unable to find textarea by label text", field);
}
```

For more information on members provided by `SeleniumWTextAreaWebElement` see:

  - [[SeleniumWComponentInputWebElement]]; and
  - [[SeleniumWComponentWebElement]].

From v1.4 onwards `SeleniumWTextAreaWebElement` also provides:

  - `int getMaxLength()`

  ``` java
@Test
public void testMaxLength() {
  SeleniumWComponentsWebDriver driver = getDriver();
  String labelText = "Provide details";
  int expected = "200";
  SeleniumWTextAreaWebElement field =
    driver.findWTextArea(new ByLabel(labelText, false));
  Assert.assertEquals("did not get expected maxLength attribute",
    expected, field.getMaxLength());
}
  ```
  - `void clearContent()` to remove all content from the WTextArea which may be useful for testing `sendKeys`, `setContent` etc.

  ``` java
// assume a WTextArea with existing (unknown) text content:
@Test
public void clearContent() {
  SeleniumWComponentsWebDriver driver = getDriver();
  String labelText = "Pre-set details";
  SeleniumWTextAreaWebElement field =
    driver.findWTextArea(new ByLabel(labelText, false));
  // precondition: the field is known to not be empty
  Assert.assertNotEquals("Field should not be empty", "", field.getValue());
  field.clearContent();
  Assert.assertEquals("Field should be empty", "", field.getValue());
  // one may then use sendKeys to set new content.
}
  ```

### Known errors

In v1.3 and before the override of `boolean isReadOnly()` in `SeleniumWTextAreaWebElement` will provide a false negative if the WTextArea is in [rich-text mode](#rich-text-mode).

## Related components

  - [[WComponent form controls]]
  - [[WTextField]]
  - [[HtmlSanitizerUtil]]

## Further information

  - [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WTextArea.html);
  - [[List of WComponents]].
