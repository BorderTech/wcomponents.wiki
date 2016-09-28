WTextArea is a component for creating a multi-line text input field. It has an option to use a rich-text (actually HTML) input which for convenience we will refer to as "rich-text mode".

<!-- TOC depthFrom:2 depthTo:3 withLinks:1 updateOnSave:0 orderedList:0 -->

- [Using WTextArea](#using-wtextarea)
	- [Creating a WTextArea](#creating-a-wtextarea)
	- [Using Rich Text](#using-rich-text)
- [Accessibility](#accessibility)
	- [Labeling a WTextArea](#labeling-a-wtextarea)
- [Access Keys](#access-keys)
- [HTML output](#html-output)
	- [Text mode](#text-mode)
	- [Rich Text mode](#rich-text-mode)
- [UI Properties](#ui-properties)
	- [The maxLength property](#the-maxlength-property)
	- [The minLength property](#the-minlength-property)
	- [The rows property](#the-rows-property)
	- [The cols property](#the-cols-property)
	- [User override of rows and cols](#user-override-of-rows-and-cols)
	- [The richText property](#the-richtext-property)
	- [Default focus](#default-focus)
	- [The htmlClass property](#the-htmlclass-property)
- [Related components](#related-components)
- [Further information](#further-information)

<!-- /TOC -->

## Using WTextArea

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

When in read-only mode the WTextArea outputs unescaped XHTML as part of its payload. To provide a performant mechanism to improve output safety WTextArea provides a mechanism to use [[HtmlSanitizerUtil]] to sanitize content in the output stream. For more details see [[HtmlSanitizerUtil]].

``` java
WTextArea taRichText = new WTextArea();
// turn on rich-text
taRichText.setRichTextArea(true);

// Turns on output sanitization. This may be set even if the
// WTextArea is not in read-only mode as sanitization only
// occurs if required.
taRichText.setSanitizeOnOutput(true);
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

A [[WLabel]] for a WTextArea may be given an [[access key|Using Access Keys]] to provide rapid keyboard access.

## HTML output

### Text mode

When interactive but not in rich-text mode a WTextArea will output a [HTML textarea element](https://html.spec.whatwg.org/multipage/forms.html#the-textarea-element) (and optionally a [HTML output element](https://html.spec.whatwg.org/multipage/forms.html#the-output-element)). This is an interactive, form bound control and therefore may not be used in any context where the content model forbids this content category.

![example WTextArea](img/WTextArea.png)

If the readOnly property is set then the output will be a HTML `pre` element containing the text value of the component. This element will attempt to maintain white space equivalence with the textarea.

![example WTextArea in read-only mode](img/WTextArea-readonly.png)

### Rich Text mode

If the WTextArea is in rich text mode it will output an application which includes non-phrasing content and form-bound content and therefore may not be used in any context where the content model forbids this content category. The Rich-text control is implemented using [tinyMCE](https://www.tinymce.com/).

When in read-only mode a rich-text WTextArea will output a div element and the HTML content of that WTextArea. The HTML content is not escaped but may be sanitized.

## UI Properties

WTextArea supports the same properties as [[WTextField]] with the following variations:

  - the `maxLength` property is implemented differently ([see below](#the-maxlength-property));
  - the `size` property is not supported;
  - the `pattern` property is not supported;
  - the `buttonId` has no impact as a textarea does not cause a form submission when the user presses the `ENTER` key.

### The maxLength property

The `maxLength` property indicates the maximum number of characters which are acceptable in the WTextArea.

A user may enter more than the `maxLength` number of characters. This is to allow users to enter or paste a large amount of text (possibly from an existing, external source) and then edit it down to fit.

The characters remaining ticker will show the `maxLength` minus the currently entered characters but does not count multi-byte or multi-char characters as multiple characters. When the user has entered more than `maxLength` characters the counter will display a negative number and the WTextArea may be placed in an invalid state but the user will still be able to enter further text.

#### The characters remaining ticker

This is a usability enhancement for WTextArea with maxLength set. It provides the user with feedback of how many characters remain within the allowed [`maxLength`](#the-maxlength-property). This is a guide only as it reports keyboard characters and does not take into account any keyboard character in the content which may be HTML escaped (such as &lt; or &amp;). The characters remaining ticker is incompatible with [`richText`](#the-richtext-property).

![example WTextArea showing characters remaining](img/WTextArea-ticker.png)

### The minLength property

This property is an Integer value which indicates the minimum number of characters which should be entered into the WTextArea if any input is added at all. This is based on characters, not on bytes, and is character set dependent.

#### minLength does not imply mandatory

Setting a `minLength` will not automatically make the WTextArea mandatory. The `minLength` is validated only if the WTextArea has user input. To make a WTextArea mandatory use the `required` property. These properties may be used in conjunction to enforce a required minimum content input by the user.

### The rows property

This is used to set the vertical size of the HTML textarea to this number of visible rows. If this property is not specified the height of the textarea will be determined by the user agent. This is not implemented in [rich-text mode](#the-richtext-property).

![example WTextArea with rows set](img/WTextArea-rows.png)

### The cols property

This is used to set the vertical size of the HTML textarea to this number of visible 'columns'. This is not implemented in [rich-text mode](#the-richtext-property).

Whilst seemingly analogous to the [[WTextField]] size property user-agents use fundamentally different techniques to calculate the size of the replaced UI widget for both of these element types and they are not the same. A [[WTextField]] with a `size` of 30, for example, will not necessarily be the same width as a WTextArea with a `cols` of 30.

If this property is not specified the height of the textarea will be determined by the user agent. This property may be over-ridden if the WTextArea is added to a [[WFieldLayout]] by setting the [[WField]]'s inputWidth property. The maximum width of a WTextArea is determined by its containing element but may be overridden by the cols property if the containing element has automatic width (such as a cell in a horizontal [[FlowLayout|WPanel FlowLayout]]).

Setting cols _may_ result in the textarea not being able to be resized to fit its container on small viewports. In may cases it _may_ be more appropriate to use [[WField]] `setInputWidth(int)` to control the width of a WTextArea.

![example WTextArea with cols set](img/WTextArea-cols.png)

When in read-only mode the WTextArea will attempt to retain the rows and columns set and any white space entered as part of the user entry.

![example WTextArea in read-ony mode with rows and cols set](img/WTextArea-readonly-rowscols.png)

### User override of rows and cols

Most modern browsers allow the user to resize textareas.

### The richText property

This is used to indicate that the WTextArea should provide a means for the user to input HTML content. The default implementation uses [tinyMCE](https://www.tinymce.com). The global [tinyMCE](https://www.tinymce.com) configuration is set in XSLT in the template found in `wc.ui.root.n.tinyMCEConfig.xsl` (which may be overridden per theme) but individual instances of WTextArea may have their own configuration.

### Default focus

A WTextArea in an enabled, interactive state may be set as the default focus point for a page. If this is specified it **must** comply with accessibility principles regarding focus and not put users into a position where they may skip content required for full understanding of the current view.

### The htmlClass property

This property allows one or more values to be added to the component's textarea element (or wrapper element if in a read-only state). This can be used for fine-grain styling of specific components but should be used with care. For more information see [[WComponents HTML class property]].

## Related components

  - [[WComponent form controls]]
  - [[WTextField]]
  - [[HtmlSanitizerUtil]]

## Further information

  - [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WTextArea.html);
  - [SchemaDoc](http://bordertech.github.io/wcomponents/schema/textArea_xsd.html);
  - [[List of WComponents]].
