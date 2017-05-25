WColumn is a required component of a [[WRow]]. Each WColumn holds content, the [[WRow]] holds the columns.
<!-- TOC depthFrom:2 depthTo:3 withLinks:1 updateOnSave:0 orderedList:0 -->

- [HTML output](#html-output)
	- [Diagram information](#diagram-information)
	- [Screenshot of a typical implementation](#screenshot-of-a-typical-implementation)
- [UI-related Properties](#ui-related-properties)
	- [The align property](#the-align-property)
	- [The width property](#the-width-property)
	- [The htmlClass property](#the-htmlclass-property)
- [Responsive design](#responsive-design)
- [Naming contexts](#naming-contexts)
- [Related components](#related-components)
- [Further information](#further-information)

<!-- /TOC -->

## HTML output

WColumn outputs a [HTML div element](https://html.spec.whatwg.org/multipage/semantics.html#the-div-element). Any component may be added to a WColumn.

### Diagram information

In the diagrams illustrating the various settings for WColumn the content of each WColumn is comprised of a [[WPanel]] each of which has a border; this is done to provide easy recognition of the column boundaries.

### Screenshot of a typical implementation

![Screen shot of WColumn](img/WRow.png)

## UI-related Properties

The following are the properties of WColumn which are available for manipulation within an application and which have a UI consequence.

### The align property

This property determines how the components added to the WColumn will be presented in the UI. Available settings for this property are:

* `LEFT` (default) in which components in a WColumn are left aligned relative to the column;
* `RIGHT` in which components in a WColumn are right aligned relative to the column;
* `CENTER` in which components in a WColumn are center aligned relative to the column.

#### A screen shot showing WColumn alignment

![Screen shot of WColumns with different alignment](img/WColumn-alignment.png)

### The width property

This property indicates how wide the WColumn should be. This is indicated as `0` for undefined or a positive Integer (1 - 100) and is translated as a percentage of the available width (the width of the notional content box of the parent container).

There is no default for WColumn width. The percentage width of all WColumn must be explicitly specified in the UI specification. If a `hgap` is applied to a [[WRow]] to separate WColumns then the actual width of the WColumn will be slightly smaller than the specified width. This is usually negligible. An example showing this is in the [[WRow]] documentation.

``` java
// The WColumn width may be set on the constructor
WColumn column = new WColumn(25); // 25% wide
```

The `width` is translated as a percentage to cope with the many variables which determine the user's viewport size. This makes columns a better structural layout element than would be the case if absolute widths were used and a more rigid structural layout than [[FlowLayout|WPanel FlowLayout]].

When building an application UI one may specify a WColumn width as `0`. This will result in the output HTML not applying a width to the column's artefact. One would then use custom CSS, possibly in conjunction with a [[htmlClass property|WComponents HTML class property]] setting, to set the desired width of the column.

``` java
// The WColumn width may be 'undefined'
WColumn column = new WColumn();
// then set a htmlClass to allow styling.
column.setHtmlClass("responsive-col-25"); // could mean anything.
```

#### A screen shot showing WColumn width

![Screen shot of WColumns with different widths](img/WColumn-width.png)

### The htmlClass property

See [[WComponents HTML class property]].

## Responsive design

Information about responsive design and WColumn can be found at [[WRow responsive design|WRow#responsive-design]]

## Naming contexts

WColumn may be used to create a [[naming context|WNamingContext#using-naming-contexts]] rather than using a separate [[WNamingContext]].

## Related components

* [[WRow]]
* [[ColumnLayout|WPanel ColumnLayout]]

## Further information
* [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WColumn.html);
* [[Responsive design]];
* [[List of WComponents]].
