WPanel is a layout and container component. It has options which determine the HTML output element, the appearance of the container and its content load behaviour.

## HTML output

All WPanels output a single block element. This element may then contain other elements depending upon the layout of the WPanel and/or the type of the WPanel.

### Determining the top level HTML element

* If the WPanel `Type` is `HEADER` then the top level element will be a header element; else
* if the WPanel `Type` is `FOOTER` then the top level element will be a footer element; else
* if the WPanel `Type` is `CHROME` or `ACTION` then the top level element will be a section element; else
* the top level element will be a div.

## Laying out the WPanel's content

WPanel has a number of options for content layout. These options make WPanel a fundamental layout component along with [[WRow]], [[WColumn]] and [[WFieldLayout]].

The available layout are:

* [[ColumnLayout|WPanel ColumnLayout]] which splits the content into a predetermined set of columns. The content added to the panel is then allocated one component to each column. When the number of components added to the panel exceeds the number of columns a new row is created containing the same number of columns. Each column may be set to a specific size and alignment.
* [[FlowLayout|WPanel FlowLayout]] which allows for horizontal and vertical flows of components with optional gaps between each added component.
* [[BorderLayout|WPanel BorderLayout]] which allocates content to specific regions of the panel.
* [[GridLayout|WPanel GridLayout]] which makes an n × m grid of components where each cell in the grid has the same width and each cell in any rows of the grid will be equal in height to all other cells in that row. The width of the cells is determined by the number of columns in the grid.
* [[ListLayout|WPanel ListLayout]] which makes a list element (OL or UL) and makes each added component into a list item. The lists are able to be styled to appear vertical or horizontal and the item separators are able to be adjusted.

The WPanel may also contain simple content in which case all components added to the panel are arranged according to their theme determined or native HTML layout.

## UI Properties

The following constitutes a description of WPanel properties which are able to be set within a WComponents application and which have a UI consequence. It does not provide information on properties and settings which are either not available for change within an application or which have no UI consequence for any allowed setting of a particular property. All properties are optional unless specified otherwise.

### The Type property

Required property, default `Type.PLAIN`.

The Type property determines how the container will appear and it is used (sometimes in conjunction with the layout of the panel to determine the HTML element output into the web page). It is the single most important property for determining the appearance of a section of content contained in a WPanel. The following types are supported:

#### Type.PLAIN

The panel is a block container with no specified UI impact. In effect this is a plain HTML div element. This is the default type if no `WPanel.Type` is specified.

#### Type.ACTION

The WPanel `Type.ACTION` is a decorated panel with an exposed title as part of its decoration. In this respect it is similar to a WPanel of Type.CHROME (see below). Unlike `Type.CHROME`, `Type.ACTION` is not hierarchy aware.

The title of the panel is part of the panel decoration and it is a HTML H1 Element. A WPanel of `Type.ACTION` is sectioning content.

#### Type.BANNER

This `WPanel.Type` is not currently implemented in the default WComponents theme. This Type is deemed superfluous and may be removed.

#### Type.BLOCK

A 'block' type panel has padding around the edges. The padding is fixed and is determined by the theme in line with any available design standards. This Type is deemed superfluous and may be removed.

#### Type.BOX

A box panel has a border and an internal pad to keep the content off of the border. The border style is determined by the theme in line with any available design standards.

#### Type.CHROME

A WPanel with this type is (according to the JavaDoc) a panel with a title displayed and a border. The title of the panel is part of the panel decoration and it is a HTML H1 Element. A WPanel of Type.CHROME is sectioning content.

WPanels with `Type.CHROME` should be used **only** to delineate significant sections of UI. For more information see [[WPanel Type CHROME]].

#### Type.FEATURE

The feature panel is highlighted by a background colour and border. An internal pad is used to move the content off of the border.

#### Type.FOOTER

The footer panel outputs a HTML footer element and is only intended for use at the very bottom of an application.

#### Type.HEADER

`Type.HEADER` outputs a HTML HEADER element with a role of "banner" and is only intended for use at the very top of an application.


### Hidden property

A WPanel may be hidden on page load. This property is determined by a WSubordinateControl. If a WPanel has an AJAX Mode of lazy then its content will be fetched only if it is made visible.

### Title property

The title property serves two purposes. If the` WPanel.Type` is `CHROME` or `ACTION` then the title property is output in the UI as part of the panel decoration. When the WPanel also has its `accessKey` property set then the panel will contain an entry in a [[WSkipLinks]] list and the title is exposed as the link text.

If the `WPanel.Type` is `CHROME` or `ACTION` and the WPanel does not have a title then it will have a placeholder for the title. It is an accessibility failure to have a WPanel of `Type.CHROME` or `Type.ACTION` without a title.

### buttonId property

This property is used to set a default submit [[WButton]] for all text type inputs which are in the content of the panel. This default submit [[WButton]] can be overridden by a nested WPanel or by any individual WComponent which also has a `buttonId` property.

It is recommended that at the very least a `buttonId` be added to the outermost WPanel which contains all form control components in an application. If the application has no default submit [[WButton]] then the first [[WButton]] or submitting [[WMenuItem]] in source order will be triggered if the user presses the `enter` key in a text input field. This will rarely be the expected control.

### AccessKey property

A WPanel may be given a numeric access key (1-9). This is not the equivalent of a form control `accesskey` but instead is used to create the [[WSkipLinks]] accessibility enhancement. See [[WSkipLinks]] for more information.

### Mode property

The `mode` property is used to set the AJAX content loading mode for the WPanel. For information about performance optimisation using `modes` see [[Ajax modes]].

#### Mode.LAZY

In LAZY mode the content of the WPanel is requested from the server when the panel is made visible in the client. If the panel is visible on page load the content will form part of the original page and no AJAX request will be made.

#### Mode.EAGER

In EAGER mode the content of the WPanel is requested as soon as the page loads and is added to the panel as soon as it is available. This will occur whether or not the panel is visible in the client UI.

## Margins

WPanel is a marginable component.

## Alternatives to WPanel

* [[WCollapsible]]
* [[WContainer]]
* [[WFieldLayout]]
* [[WRow]] with [[WColumns]]
* [[WSection]]
* [[WTabSet]]

## Related Components

* [[BorderLayout|WPanel BorderLayout]]
* [[ColumnLayout|WPanel ColumnLayout]]
* [[FlowLayout|WPanel FlowLayout]]
* [[GridLayout|WPanel GridLayout]]
* [[ListLayout|WPanel ListLayout]]

## Further information

* [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WPanel.html);
* [SchemaDoc](https://bordertech.github.io/wcomponents/schema/panel_xsd.html);
* [[List of WComponents]].
