WSection is a component used to create discrete major sections in pages. These sections must have a meaningful heading.

## Contents

<!-- TOC depthFrom:2 depthTo:4 withLinks:1 updateOnSave:0 orderedList:0 -->

- [Contents](#contents)
- [Appearance](#appearance)
	- [Heading](#heading)
- [HTML output](#html-output)
	- [The Heading](#the-heading)
- [UI Properties](#ui-properties)
	- [The mode property](#the-mode-property)
	- [The hidden property](#the-hidden-property)
- [Margins](#margins)
- [Interaction with WPanel](#interaction-with-wpanel)
	- [Naming context](#naming-context)
	- [Skip links](#skip-links)
	- [WPanel Type.CHROME](#wpanel-typechrome)
- [Docking menu bars](#docking-menu-bars)
- [HeadingLevels in content](#headinglevels-in-content)
- [Theme developers notes](#theme-developers-notes)
	- [Sass](#sass)
	- [Header structure](#header-structure)
- [Related Components](#related-components)
- [Further information](#further-information)

<!-- /TOC -->

## Appearance

WSection is a major content container with a title. Its appearance is entirely determined by the theme in use. The illustration below is of the default theme as of version 1.2.6 viewed in Google Chrome on OS X.

![Sample simple WSection](img/WSection.png)

### Heading

The default arrangement of the [[WDecoratedLabel]] is that the body segment is expected to contain text and will occupy most of the width of the WSection. The head and tail segments, if they are present, will occupy as little space as possible but will not allow their content to wrap. It is expected that each segment will contain a **single** [[image|WImage]], [[icon|HtmlIconUtil]], [[button|WButton]] or [[flyout menu|WMenu]], though this is not, of course, able to be enforced.

## HTML output

A WSection outputs a [HTML section element](https://html.spec.whatwg.org/multipage/semantics.html#the-section-element). WSection outputs non-phrasing content and **must not** be placed in any container WComponent which may only [[contain phrasing content|WComponent content models#components-which-require-phrasing-content]].

### The Heading

The [[WDecoratedLabel]] outputs a [HTML header element](https://html.spec.whatwg.org/multipage/semantics.html#the-header-element) containing a [div element](https://html.spec.whatwg.org/multipage/semantics.html#the-div-element) for each of the [[WDecoratedLabel]]'s head and tail and a [h1 element](https://html.spec.whatwg.org/multipage/semantics.html#the-h1,-h2,-h3,-h4,-h5,-and-h6-elements) for the body. The head and tail can contain any other WComponent whereas the body may only contain text or WComponents which output phrasing content (as per [[WHeading]]).

The body element of the WDecoratedLabel **must** contain at least one of: text content (which is not merely whitespace); or an image with a non-empty `alt` attribute. If this is not done a placeholder title _may_ be inserted.

## UI Properties

The following are the properties of WSection which are available for manipulation within an application and which have a UI or interaction consequence.

### The mode property

The `mode` property is used to set the AJAX content loading mode for the WSection. For information about performance optimisation using `modes` see [[Ajax modes]]. The modes which are available to WSection are:

  -   `Mode.LAZY`

  In `LAZY` mode the content of the WSection is requested from the server when the WSection is made visible in the client. If the WSection is visible on page load the content will form part of the original page and no AJAX request will be made.

  - `Mode.EAGER`

  In `EAGER` mode the content of the WSection is requested as soon as the page loads and is added to the WSection as soon as it is available. This will occur whether or not the WSection is visible in the client UI.

### The hidden property

A WSection may be hidden on page load. When hidden the WSection is not available to any compliant user agent. It is present in the source and is not obscured in any way. This property is determined by a [[WSubordinateControl]]. When a WSection is hidden its heading and all of its content is hidden. If a WSection has a [`mode`](#the-mode-property) of `LAZY` then its content will be fetched only if it is made visible.

## Margins

WSection is a [[marginable|Margin]] component.

## Interaction with WPanel

WSection has a mandatory [[WPanel]] child component which is used to hold and lay out the section's content. For most uses this [[WPanel]] should not have its [[`Type` property|WPanel#the-type-property]] set. The [[WPanel]] child should **never** have its [[`Type` property|WPanel#the-type-property]] set to [[`Type.CHROME`|WPanel#typechrome]] or [[`Type.ACTION`|WPanel#typeaction]].

### Naming context

WSection may be used to create a [[naming context|WNamingContext#using-naming-contexts]] rather than using a separate [[WNamingContext]].

### Skip links

[[WPanel]] and [[WSkipLinks]] interact using [[WPanel]]'s [[`accesskey`|WPanel#the-accesskey-property]] and [[`title`|WPanel#the-title-property]] properties to produce a set of quick-access internal links. It is good practice to use a [[WPanel]] which has an exposed title to create skip-links as then there is a correlation between the link text and the destination container. The [[WPanel]] child of WSection may have an `accesskey` and have its `title` set to the displayed text in the WSection's [[WDecoratedLabel]] body segment. This allows a skip-link to target a WSection.

### WPanel Type.CHROME

WSection is similar to [[WPanel]] of [[`Type.CHROME`|WPanel#typechrome]] but allows some other components to be placed into the heading element whereas [[WPanel]] of [[`Type.CHROME`|WPanel#typechrome]] allows only text in the heading. It is expected that [[WPanel]] of [[`Type.CHROME`|WPanel#typechrome]] will be phased out in favour of WSection.

## Docking menu bars

Under some circumstances a [[WMenu]] of [[`MenuType.BAR`|WMenu#the-type-property]] may be positioned so that it appears to be [["docked" to the WSection|WMenu#docking-menu-bars]]. For more details see [[WMenu - docking menu bars|WMenu#docking-menu-bars]].

![WSection with a docked WMenu](img/WMenu-docked.png)

## HeadingLevels in content

If a [[WHeading]] or [[WCollapsible]] (with its [[HeadingLevel]] set) is placed into the content [[WPanel]] of a WSection it should have a [[HeadingLevel]] set appropriately. The highest level of heading **must** use `HeadingLevel.H2`. The [[WDecoratedLabel]] body segment produces a [h1 element](https://html.spec.whatwg.org/multipage/semantics.html#the-h1,-h2,-h3,-h4,-h5,-and-h6-elements) which provides the context for the [h2](https://html.spec.whatwg.org/multipage/semantics.html#the-h1,-h2,-h3,-h4,-h5,-and-h6-elements).

## Theme developers notes

There is a lot going on here and some overlap with [[WPanel]] Types `CHROME` and `ACTION`, [[WMessageBox]] and the message box portion of [[WValidationErrors]].

### Sass

The default structure and colours for WSection are mostly able to be configured using Sass variables. If the variables are set such that none of the default Sass outputs CSS then sections will be mostly transparent containers with structured headings as illustrated below.

![WSection with all Sass variables diabled](img/WSection-sass-null.png)

| Variable                         | Notes                                                                                                        |
|----------------------------------|--------------------------------------------------------------------------------------------------------------|
|`$wc-section-header-size`         |If set to -1 then the h1 in all sections will inherit the default h1 size, weight and margin from your theme. |
|`$wc-section-use-border`          |If set to -1 then sections will not apply a default border.                                                   |
|`$wc-section-space-normal`        |If set to a dimension > 0 uses this as the space between the edge of the section and the content.             |
|`$wc-section-space-header`        |If set to a dimension > 0 this is used as the space between the edge of the header and the header content.    |
|`$wc-section-space-reduced`       |The equivalent of `$wc-section-space-normal` when on narrow screens unless `$wc-gap-reduce-when-narrow` == -1.|
|`$wc-section-space-header-reduced`|The equivalent of `$wc-section-space-header` when on narrow screens unless `$wc-gap-reduce-when-narrow` == -1.|

WSection colours are only applied to the headers and also apply to [[WPanel]] [[Type.CHROME|WPanel Type CHROME]].

| Variable                                 | Notes                                                                                                 |
|------------------------------------------|-------------------------------------------------------------------------------------------------------|
|`$wc-ui-color-section-heading-bg`         |The background of the heading of a section. If this is set to -1 then none of the header colours apply.|
|`$wc-ui-color-section-heading-fg`         |The foreground of the heading of a section.                                                            |
|`$wc-ui-color-section-heading-fg-disabled`|The foreground colour of disabled links and link-like buttons in the section heading.                  |

### Header structure

The header of WSection uses a table layout to allow the [[WDecoratedLabel]]'s body segment to occupy as much space as possible. We think you should probably leave this alone for your own sanity. The decision to make the [[WDecoratedLabel]]'s head and tail segments not wrap was done to allow them to flex out (without using a flex layout) whilst still allowing the body to occupy most of the space.

Why have this convoluted set up? Well a section element needs a heading and we decided to apply `h1` to sections as it is allowed by the spec and WCAG 2.0 and it makes it easier for developers to get the heading levels right. But `h1` can only accept phrasing content so it prevents us from doing smart things like putting a menu into the header bar.

Come up with a better solution and we will happily take it!

## Related Components

* [[WPanel]]
* [[WPanel Type ACTION]];
* [[WPanel Type CHROME]];

## Further information

* [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WSection.html);
* [[List of WComponents]].
