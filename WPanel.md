WPanel is a layout and container component. It has options which determine the HTML output element, the appearance of the container and its content load behaviour.

<!-- TOC depthFrom:2 depthTo:4 withLinks:1 updateOnSave:0 orderedList:0 -->

- [Accessibility](#accessibility)
- [HTML output](#html-output)
	- [Determining the top level HTML element](#determining-the-top-level-html-element)
- [Layouts](#layouts)
- [UI Properties](#ui-properties)
	- [The Type property](#the-type-property)
		- [Type.ACTION](#typeaction)
		- [Type.BANNER](#typebanner)
		- [Type.BLOCK](#typeblock)
		- [Type.BOX](#typebox)
		- [Type.CHROME](#typechrome)
		- [Type.FEATURE](#typefeature)
		- [Type.FOOTER](#typefooter)
		- [Type.HEADER](#typeheader)
		- [Type.PLAIN](#typeplain)
	- [The hidden property](#the-hidden-property)
	- [The title property](#the-title-property)
	- [The defaultSubmitButton](#the-defaultsubmitbutton)
	- [AccessKey property](#accesskey-property)
	- [Mode property](#mode-property)
- [Margins](#margins)
- [Naming context](#naming-context)
- [Alternatives to WPanel](#alternatives-to-wpanel)
- [Related components](#related-components)
- [Further information](#further-information)

<!-- /TOC -->

## Accessibility

WPanel is a generic layout component therefore has few accessibility concerns.

   1. If a [[WSkipLinks]] component is also in a view then any WPanel which has its [`accessKey` property](#accesskey-property) set must also have its [`title` property](#the-title-property)] set to an appropriate value.
   2. If a WPanel is of [Type.ACTION](#typeaction) or [Type.CHROME](#typechrome) then it **must** have an appropriate value set for its [`title` property](#the-title-property)].

## HTML output

All WPanels output a single block element. This element may then contain other elements depending upon the layout of the WPanel and/or the [`type` property](#the-type-property)].

### Determining the top level HTML element

  - If the [WPanel `Type` is `HEADER`](#typeheader) then the top level element will be a [header element](https://html.spec.whatwg.org/multipage/semantics.html#the-header-element); else
  - if the [WPanel `Type` is `FOOTER`](#typefooter) then the top level element will be a [footer element](https://html.spec.whatwg.org/multipage/semantics.html#the-footer-element); else
  - if the WPanel `Type` is [`CHROME`](#typechrome) or [`ACTION`](#typeaction) then the top level element will be a [section element](https://html.spec.whatwg.org/multipage/semantics.html#the-section-element); else
  - the top level element will be a [div element](https://html.spec.whatwg.org/multipage/semantics.html#the-div-element).

WPanel **must not** be placed in any container WComponent which may only [[contain phrasing content|WComponent content models#components-which-require-phrasing-content]].

## Layouts

WPanel has a number of options for content layout. These options make WPanel a fundamental layout component along with [[WRow]], [[WColumn]] and [[WFieldLayout]].

The available layout are:

  - [[ColumnLayout|WPanel ColumnLayout]] which splits the content into a predetermined set of columns. The content added to the panel is then allocated one component to each column. When the number of components added to the panel exceeds the number of columns a new row is created containing the same number of columns. Each column may be set to a specific size and alignment.
  - [[FlowLayout|WPanel FlowLayout]] which allows for horizontal and vertical flows of components with optional gaps between each added component.
  - [[BorderLayout|WPanel BorderLayout]] which allocates content to specific regions of the panel.
  - [[GridLayout|WPanel GridLayout]] which makes an `n × m` grid of components where each cell in the grid has the same width and each cell in any rows of the grid will be equal in height to all other cells in that row. The width of the cells is determined by the number of columns in the grid.
  - [[ListLayout|WPanel ListLayout]] which makes a list element (OL or UL) and makes each added component into a list item. The lists are able to be styled to appear vertical or horizontal and the item separators are able to be adjusted.

The WPanel may also contain simple content in which case all components added to the panel are arranged according to their theme determined or native HTML layout.

## UI Properties

The following constitutes a description of WPanel properties which are able to be set within a WComponents application and which have a UI consequence. It does not provide information on properties and settings which are either not available for change within an application or which have no UI consequence for any allowed setting of a particular property. All properties are optional unless specified otherwise.

### The Type property

The Type property determines how the container will appear and it is used to determine the HTML element output into the web page. It is the single most important property for determining the appearance of a section of content contained in a WPanel. The following types are supported:

#### Type.ACTION

This `Type` is deprecated in favour of [[WSection]].

> An action panel is similar to [CHROME](#typechrome) but with a different appearance. It is intended to be used once per screen to highlight the main area of activity.

For more information see [[WPanel Type ACTION]].

#### Type.BANNER

This `Type` is deprecated in favour of [[WSection]]. This `WPanel.Type` is not currently implemented in the default WComponents theme.

> A titled panel which is similar to [CHROME](#typechrome) but with a fancier border.

#### Type.BLOCK

This `Type` is deprecated in favour of [Type.PLAIN](#typeplain) and [[Margin]].

> A 'block' type panel has padding around the edges.

The padding is fixed and is determined by the theme in line with any available design standards. The 'border' in the illustration below is a [[WHorizontalRule]] the same width as the WPanel to demonstrate the padding.

![WPanel type BLOCK](img/WPanel-block.png)

#### Type.BOX

> A box panel has a border.

A box panel has a border and an internal pad to keep the content off of the border. The border style is determined by the theme in line with any available design standards.

![WPanel type BOX](img/WPanel-box.png)

#### Type.CHROME

This `Type` is deprecated in favour of [[WSection]].

> A panel with a title displayed in a border.

For more information see [[WPanel Type CHROME]].

#### Type.FEATURE

> The feature panel is highlighted by a background colour and border.

Internal padding is used to move the content off of the border.

![WPanel type FEATER](img/WPanel-feature.png)

#### Type.FOOTER

> The footer panel is only intended for use at the very bottom of an application.

The footer panel outputs a [HTML footer element](https://html.spec.whatwg.org/multipage/semantics.html#the-footer-element).

![WPanel type FOOTER](img/WPanel-footer.png)

#### Type.HEADER

> The header panel is only intended for use at the very top of an application.

`Type.HEADER` outputs a [HTML header element](https://html.spec.whatwg.org/multipage/semantics.html#the-header-element) with a role of "banner" and is only intended for use at the very top of an application.

![WPanel type HEADER](img/WPanel-header.png)

#### Type.PLAIN

> A plain panel.

The panel is a block container with no specified UI impact. In effect this is a plain [HTML div element](https://html.spec.whatwg.org/multipage/semantics.html#the-div-element). This is the default type if no `Type` is specified.

### The hidden property

A WPanel may be hidden on page load. This property is determined by a [[WSubordinateControl]]. If a WPanel has an [AJAX Mode](#mode-property) of `LAZY` then its content will be fetched _only_ if it is made visible.

### The title property

This property sets a text title for a WPanel and is **only** used if:

  - the [`WPanel.Type`](#the-type-property) is `CHROME` or `ACTION`; or
  - the current view contains a [[WSkipLinks]] component.

The title property serves two purposes:

 - If the` WPanel.Type` is `CHROME` or `ACTION` then the `title` property is output in the UI as part of the panel decoration. In this case the `title` is **mandatory**.

 - If a [[WSkipLinks]] component is in the current view and the WPanel also has its [`accessKey` property](#accesskey-property) set then the WPanel will contain an entry in the [[WSkipLinks]] list and the `title` is exposed as the link text.

If the `WPanel.Type` is `CHROME` or `ACTION` and the WPanel does not have a title (or its title os set to an empty or whitespace-only string) then it will have a placeholder for the title. **You will not want this placeholder**. It is an accessibility failure to have a WPanel of `Type.CHROME` or `Type.ACTION` without a title.

### The defaultSubmitButton

This property is used to set a default submit [[WButton]] for all text type inputs which are in the content of the panel. This default submit [[WButton]] can be overridden by a nested WPanel or by any individual WComponent which also has a `defaultSubmitButton` set. This is discussed in more detail in [[Implicit form submission]].

It is recommended that at the very least a `defaultSubmitButton` be added to the outermost WPanel which contains all form control components in an application. If the application has no default submit [[WButton]] then the first [[WButton]] or submitting [[WMenuItem]] in source order will be triggered if the user presses the `ENTER` key in a text input field. This will rarely be the expected control.

``` java
// Given WPanel panel and WButton button
panel.setDefaultSubmitButton(button);
```

### AccessKey property

A WPanel may be given a numeric access key (1-9). This is not the equivalent of a form control `accesskey` but instead is used to create the [[WSkipLinks]] accessibility enhancement. See [[WSkipLinks]] for more information.

### Mode property

The `mode` property is used to set the AJAX content loading mode for the WPanel. For information about performance optimisation using `modes` see [[Ajax modes]]. The modes which are available to WPanel are:

  -   `Mode.LAZY`

  In `LAZY` mode the content of the WPanel is requested from the server when the panel is made visible in the client. If the panel is visible on page load the content will form part of the original page and no AJAX request will be made.

  - `Mode.EAGER`

  In `EAGER` mode the content of the WPanel is requested as soon as the page loads and is added to the panel as soon as it is available. This will occur whether or not the panel is visible in the client UI.

## Margins

WPanel is a [[marginable|Margin]] component.

## Naming context

WPanel may be used to create a [[naming context|WNamingContext#using-naming-contexts]] rather than using a separate [[WNamingContext]].

## Alternatives to WPanel

  - [[WCollapsible]]
  - [[WContainer]]
  - [[WFieldLayout]]
  - [[WRow]] with [[WColumn]]s
  - [[WSection]]
  - [[WTabSet]]

## Related components

  - [[BorderLayout|WPanel BorderLayout]]
  - [[ColumnLayout|WPanel ColumnLayout]]
  - [[FlowLayout|WPanel FlowLayout]]
  - [[GridLayout|WPanel GridLayout]]
  - [[ListLayout|WPanel ListLayout]]

## Further information

  - [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WPanel.html);
  - [[List of WComponents]].
