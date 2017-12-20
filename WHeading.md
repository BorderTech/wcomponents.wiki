WHeading is a component for creating headings.

<!-- TOC depthFrom:2 depthTo:4 withLinks:1 updateOnSave:1 orderedList:0 -->

- [Why use WHeading](#why-use-wheading)
- [When not to use](#when-not-to-use)
- [Creating a WHeading](#creating-a-wheading)
  - [Heading level](#heading-level)
  - [Content](#content)
    - [Unescaped text](#unescaped-text)
- [Accessibility](#accessibility)
- [Appearance](#appearance)
  - [Margins](#margins)
  - [Customising based on HTML class](#customising-based-on-html-class)
- [HTML output](#html-output)
- [WComponents which are not headings](#wcomponents-which-are-not-headings)
- [Theme developers notes](#theme-developers-notes)
  - [Sass](#sass)
    - [Default heading states](#default-heading-states)
    - [Page headers](#page-headers)
    - [Section headings](#section-headings)
    - [WCollapsible headings](#wcollapsible-headings)
    - [WDialog headings](#wdialog-headings)
- [Related components](#related-components)
- [Further information](#further-information)

<!-- /TOC -->

## Why use WHeading

WHeading creates heading elements `h1` to `h6`. If the UI requires an application to be broken up by heading then WHeading will allow this. Note, however, that there are other ways to apply headings. Section content with in-built headings can be created using [[WSection]], [[WPanel]] PanelType.CHROME and [[WPanel]] PanelType.ACTION. [[WCollapsible]] can also create a heading from its labelling content.

## When not to use

WHeading must not be used within a piece of sectioning content if the section has no need for sub-headings or if the entire section has a single heading.

It may be more appropriate to use [[WFieldSet]] to break a form into semantic sections than to rely on headings.

## Creating a WHeading

A WHeading may be constructed using one of two constructors. Each accepts a [[HeadingLevel]] argument. One takes a String; the other a [[WDecoratedLabel]].

```java
// build with a String
WHeading simpleHeading = new WHeading(HeadingLevel.H2, "Your details");
// build with a String i18n token `I18N_HEADING`
WHeading internationalisableHeading = new WHeading(HeadingLevel.H2, I18N_HEADING);
// or, give a WDecoratedLabel headingLabel:
WHeading containerHeading = new WHeading(HeadingLevel.H2, headingLabel);
```

### Heading level

The [[HeadingLevel]] is used to indicate the level of the heading within the section hierarchy. This is a required property and has no default. You must explicitly specify the [[HeadingLevel]] of all WHeadings used in an application. For more information see [[specifying the HeadingLevel|HeadingLevel#specifying-the-headinglevel]].

The heading level can be set in a constructor or using a setter.

```java
// Set a HeadingLevel in a constructor
WHeading mainHeading = new WHeading(HeadingLevel.H1, HEADING_TEXT);
// ...
// It may be necessary to reset the heading level dependent on context
mainHeading.setHeadingLevel(HeadingLevel.H2);
```

### Content

The content of a WHeading must be appropriate for a heading and must describe the content to which the heading forms the header. For more information see [HTML specification](https://html.spec.whatwg.org/multipage/sections.html#headings-and-sections), [WCAG 2 SC 2.4.6](https://www.w3.org/TR/UNDERSTANDING-WCAG20/navigation-mechanisms-descriptive.html) and [WCAG G130](https://www.w3.org/TR/2016/NOTE-WCAG20-TECHS-20161007/G130).

A WHeading may contain simple text (which may be [unescaped](#unescaped-text)) or a [[WDecoratedLabel]]. When using [unescaped text](#unescaped-text) or [[WDecoratedLabel]] the content must still be appropriate for a heading and be phrase content only (see [[WComponent content models|WComponent content models|#phrasing-content]]).

#### Unescaped text

WHeading supports unescaped content. This means it is possible to have raw HTML in a WComponent. This is best avoided, for example the following option for creating a coloured heading is usually a **very bad idea**:

```java
WHeading unescapedHeading = new WHeading(
  HeadingLevel.H3,
  "<span style='color:red'>Red H3 (unescaped text)</span>");

unescapedHeading.setEncodeText(false);
```

If a heading contains punctuation unescaped content may be appropriate:

```java
WHeading unescapedHeading = new WHeading(
  HeadingLevel.H3, "The User‘s Details");
// if not unescaped would output "The User&quot;s Details"
unescapedHeading.setEncodeText(false);
// will now output "The User’s Details"
```


## Accessibility

All WHeadings must have palpable content and should _preferably_ have text content. The content of the heading should be appropriate for a section heading and not usually contain meta-data. Headings should be brief but descriptive. Within any given section (actual or virtual) heading should be unique. It is preferred that all headings in any screen be unique.

All WHeadings must have an appropriate [[HeadingLevel]] which conforms with [the HTML specification](https://html.spec.whatwg.org/multipage/semantics.html#the-h1,-h2,-h3,-h4,-h5,-and-h6-elements) and its [semantics of headings and sections](https://html.spec.whatwg.org/multipage/semantics.html#headings-and-sections).

WHeading outputs non-phrasing content and **must not** be placed in WComponents which must only [[contain phrasing content|WComponent content models#components-which-require-phrasing-content]]. The content model of WHeading is phrase content and so must **only** contain text or components which outputs [[phrasing content|WComponent content models#phrasing-content]]. It could be deemed inappropriate to add [[form controls|WComponent form controls]] or similar interactive components since it is difficult to argue that a control forms part of a heading. This construct is not enforced, however, so long as the components are of the correct content category.

## Appearance

The default wcomponents-theme applies a very simple appearance to headings which is designed to be easily overrideable and easy to add on to in an implementation. The screen shot below shows WHeadings at each [[HeadingLevel]].

![WHeadings at each heading level](img/WHeading.png)

### Margins

WHeading is a [[marginable|Margin]] component. If a [[Margin]] is not defined for a WHeading then the margin is determined by the theme or the client user agent.

### Customising based on HTML class

WHeading may have one or more values to be added to the component's root element. This can be used for fine-grain styling of specific components but should be used with care.

For more information see [[WComponents HTML class property]].

## HTML output

WHeading outputs an element dependent upon its [[HeadingLevel]] property. These are [h1, h2, h3, h4, h5 or h6](https://html.spec.whatwg.org/multipage/semantics.html#the-h1,-h2,-h3,-h4,-h5,-and-h6-elements) elements.

## WComponents which are not headings

Some WComponents contain labeling elements which may appear similar to headings. No WComponent outputs a `h2`...`h6` element other than WHeading. Only those components which output a default heading output a `h1` element. The components which are most commonly confused with WHeadings are:

- the summary element of a [[WCollapsible]] (unless the [[HeadingLevel]] property is set);
- the legend of a [[WFieldSet]]; and
- a [[WLabel]] associated with a WComponent which outputs a [[compound form control|WComponent form controls#wcomponents-which-output-complex-form-controls]].

## Theme developers notes

Most headings are structured and styled on the element not on the WComponent default className for WHeading (`wc-heading`). This allows us to keep the same styles across all headings, however they arise (including, for example, the heading generated from [[WCollapsible]] with [[HeadingLevel]] set.)

### Sass

Headings can mostly be styled using a set of Sass variables.

#### Default heading states

The default theme sets the font-weight of h1 - h4 to normal. This should be pretty easy to override and _may_ be made into a switchable at some point. The only other default styles set on headings are size and colour using Sass variables as below.

Variable                   | Notes
-------------------------- | -------------------------------------------------------------
`$wc-heading-h1-font-size` | Size of h1 element. Set to -1 to use user agent defaults.
`$wc-heading-h2-font-size` | Size of h2 element. Set to -1 to use user agent defaults.
`$wc-heading-h3-font-size` | Size of h3 element. Set to -1 to use user agent defaults.
`$wc-heading-h4-font-size` | Size of h4 element. Set to -1 to use user agent defaults.
`$wc-heading-h5-font-size` | Size of h5 element. Set to -1 to use user agent defaults.
`$wc-heading-h6-font-size` | Size of h6 element. Set to -1 to use user agent defaults.
`$wc-ui-color-heading`     | Colour of all headings. Set to -1 to use user agent defaults.

#### Page headers

If a WHeading is inserted into a WPanel of Type.HEADER it _may_ be styled differently from regular headings. This _should_ really only apply to h1 elements.

Variable                   | Notes
-------------------------- | -----------------------------------------------------------------------------------------------------
`$wc-header-h1-size-full`  | Size of h1 in a header panel. Set to -1 to inherit from theme default.
`$wc-header-h1-size-small` | Size of h1 in a header panel in narrow viewport. Set to -1 to inherit from `$wc-header-h1-size-full`.

A h1 element in the banner will inherit the banner foreground colour if the banner background colour is set. [[WPanel > theme developer notes > type header|WPanel#sass]].

#### Section headings

The size and colour of the h1 element in a WSection or WPanel of Type.CHROME is set by a set of Sass variables. See [[WSection > theme developer notes > section headers|WSection#sass]].

The size settings also apply to the h1 headings of [[WMessageBox]] and [[WValidationErrors]].

#### WCollapsible headings

If a [[WCollapsible]] has a [[HeadingLevel]] set the heading will be styled to match the theme's summary styles.

#### WDialog headings

The h1 heading of a WDialog is styled using Sass variables.

Variable                 | Notes
------------------------ | -----------------------------------------------------------------------------
`$wc-dialog-header-size` | The size of the dialog header. Set to -1 to use the theme's default h1 style.

## Related components

- [[HeadingLevel]]
- [[WSection]] will output a `h1` element as part of its header
- [[WPanel]] of `PanelType.CHROME` or `PanelType.ACTION` will output a h1 element as its header
- [[WCollapsible]] _may_ use a heading element as part of its labelling content if it has a [[HeadingLevel]] set

## Further information
- [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WHeading.html);
- [HTML Specification](https://html.spec.whatwg.org/multipage/semantics.html#the-h1,-h2,-h3,-h4,-h5,-and-h6-elements);
- [WCAG SC 2.4.6](https://www.w3.org/TR/UNDERSTANDING-WCAG20/navigation-mechanisms-descriptive.html);
- [WCAG G130](https://www.w3.org/TR/2016/NOTE-WCAG20-TECHS-20161007/G130);
- [[List of WComponents]].
