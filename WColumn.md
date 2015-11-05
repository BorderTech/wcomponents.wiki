WColumn is a required component of a [[WRow]]. Each WColumn holds content, the [[WRow]] holds the columns.

<figure>
![Screen shot of WColumn](img/WRow.png)
<figcaption>A screen shot showing four WColumns in a WRow</figcaption>
</figure>

## HTML output

WColumn outputs a [HTML div element](https://html.spec.whatwg.org/multipage/semantics.html#the-div-element). Any component may be added to a WColumn.

## UI-related Properties

The following are the properties of WColumn which are available for manipulation within an application and which have a UI consequence.

### The align property

This property determines how the components added to the WColumn will be presented in the UI. Available settings for this property are:

* `LEFT` (default) in which components in a WColumn are left aligned relative to the column;
* `RIGHT` in which components in a WColumn are right aligned relative to the column;
* `CENTER` in which components in a WColumn are center aligned relative to the column.

<figure>
![Screen shot of WColumns with different alignment](img/WColumn-alignment.png)
<figcaption>A screen shot showing WColumn alignment</figcaption>
</figure>

### The width property

This property indicates how wide the WColumn should be. This is indicated as a positive Integer and is translated as a percentage of the available width (the width of the notional content box of the parent container).

There is no default for WColumn width. The percentage width of all WColumn must be explicitly specified in the UI specification. If a `hgap` is applied to a [[WRow]] to separate WColumns then the actual width of the WColumn will be slightly smaller than the specified width. This is usually negligible. An example showing this is in the [[WRow]] documentation.

The `width` is translated as a percentage to cope with the many variables which determine the user's viewport size. This makes columns a better structural layout element than would be the case if absolute widths were used and a more rigid structural layout than [[FlowLayout]].

See [issue #178](https://github.com/BorderTech/wcomponents/issues/178) for a possible alteration to this.

<figure>
![Screen shot of WColumns with different widths](img/WColumn-width.png)
<figcaption>A screen shot showing WColumn width</figcaption>
</figure>

## Diagram information
In the diagrams illustrating the various settings for WColumn the content of each WColumn is comprised of a [[WPanel]] each of which has a border; this is done to provide easy recognition of the column boundaries.

## Related components

* [[WRow]]
* [[ColumnLayout]]

## Further information

* [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WColumn.html);
* [SchemaDoc](http://bordertech.github.io/wcomponents/schema/row_xsd.html#row_column).
