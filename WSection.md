WSection is a component used to create discrete major sections in pages. These sections must have a meaningful heading.

<!-- TOC depthFrom:2 depthTo:3 withLinks:1 updateOnSave:0 orderedList:0 -->

- [HTML output](#html-output)
	- [The Heading component](#the-heading-component)
- [UI Properties](#ui-properties)
	- [The mode property](#the-mode-property)
	- [The hidden property](#the-hidden-property)
- [Margins](#margins)
- [Interaction with WPanel](#interaction-with-wpanel)
	- [Skip links](#skip-links)
	- [WPanel Type.CHROME](#wpanel-typechrome)
- [Docking menu bars](#docking-menu-bars)
- [HeadingLevels in content](#headinglevels-in-content)
- [Related Components](#related-components)
- [Further information](#further-information)

<!-- /TOC -->

## HTML output

A WSection outputs a [HTML section element](https://html.spec.whatwg.org/multipage/semantics.html#the-section-element). WSection outputs non-phrasing content and **must not** be placed in any container WComponent which may only [[contain phrasing content|WComponent content models#components-which-require-phrasing-content]].

### The Heading component

The [[WDecoratedLabel]] outputs a [HTML header element](https://html.spec.whatwg.org/multipage/semantics.html#the-header-element) containing a [div element](https://html.spec.whatwg.org/multipage/semantics.html#the-div-element) for each of the [[WDecoratedLabel]]'s head and tail and a [h1 element](https://html.spec.whatwg.org/multipage/semantics.html#the-h1,-h2,-h3,-h4,-h5,-and-h6-elements) for the body. The head and tail can contain any other WComponent whereas the body may only contain text or WComponents which output phrasing content (as per [[WHeading]]).

The body element of the WDecoratedLabel **must** contain at least one of: text content (which is not merely whitespace); or an image with a non-empty `alt` attribute. If this is not done a placeholder title _may_ be inserted.

The default arrangement of the [[WDecoratedLabel]] is that the body segment is expected to contain text and will occupy most of the width of the WSection. The head and tail segments, if they are present, will occupy as little space as possible and _may_ cause their content to wrap to the smallest unbreakable content. It is expected that each segment will contain a single [[image|WImage]], icon, [[button|WButton]] or [[flyout menu|WMenu]], though this is not, of course, able to be enforced.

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

### Skip links

[[WPanel]] and [[WSkipLinks]] interact using [[WPanel]]'s [[`accesskey`|WPanel#the-accesskey-property]] and [[`title`|WPanel#the-title-property]] properties to produce a set of quick-access internal links. It is good practice to use a [[WPanel]] which has an exposed title to create skip-links as then there is a correlation between the link text and the destination container. The [[WPanel]] child of WSection may have an `accesskey` and have its `title` set to the displayed text in the WSection's [[WDecoratedLabel]] body segment. This allows a skip-link to target a WSection.

### WPanel Type.CHROME

WSection is similar to [[WPanel]] of [[`Type.CHROME`|WPanel#typechrome]] but allows some other components to be placed into the heading element whereas [[WPanel]] of [[`Type.CHROME`|WPanel#typechrome]] allows only text in the heading. It is expected that [[WPanel]] of [[`Type.CHROME`|WPanel#typechrome]] will be phased out in favour of WSection.

## Docking menu bars

Under some circumstances a [[WMenu]] of [[`MenuType.BAR`|WMenu#the-type-property]] may be positioned so that it appears to be [["docked" to the WSection|WMenu#docking-menu-bars]]. For more details see [[WMenu - docking menu bars|WMenu#docking-menu-bars]].

![WSection with a docked WMenu](img/WMenu-docked.png)

## HeadingLevels in content

If a [[WHeading]] or [[WCollapsible]] (with its [[HeadingLevel]] set) is placed into the content [[WPanel]] of a WSection it should have a [[HeadingLevel]] set appropriately. The highest level of heading **must** use `HeadingLevel.H2`. The [[WDecoratedLabel]] body segment produces a [h1 element](https://html.spec.whatwg.org/multipage/semantics.html#the-h1,-h2,-h3,-h4,-h5,-and-h6-elements) which provides the context for the [h2](https://html.spec.whatwg.org/multipage/semantics.html#the-h1,-h2,-h3,-h4,-h5,-and-h6-elements).

## Related Components

* [[WPanel]]
* [[WPanel Type ACTION]];
* [[WPanel Type CHROME]];

## Further information

* [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WSection.html);
* [SchemaDoc](https://bordertech.github.io/wcomponents/schema/section_xsd.html);
* [[List of WComponents]].
