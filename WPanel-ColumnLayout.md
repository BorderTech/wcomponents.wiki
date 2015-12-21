ColumnLayout is used to arrange content in a [[WPanel]] into a set of columns. The number, relative size and alignment of the columns is determined within the application but cannot be changed after the layout is set. Each WComponent added to a ColumnLayout will create a column. If the number of WComponents added to the layout exceeds the number of columns in the ColumnLayout then a new row of columns will be created.

If your UI design requires mutable columns then [[WRow]] and [[WColumn]] must be used.

## Diagram information
In the diagrams illustrating the various settings for ColumnLayout the ColumnLayout content is [[WPanel]]s each of which has a border (Type.BOX); this is done to provide easy recognition of the column boundaries.

![A Simple ColumnLayout](img/ColumnLayout.png)

## Using ColumnLayout

Columns are an instrinsic structural component for many web UIs and are generally mere containers for other content. Therefore there are few styling options available in ColumnLayout. The relative width of columns, and the alignment of elements within a column can be specified, as can the space between rows and columns.

The content of all columns is vertically aligned to the top of the column.

### Concerning ColumnLayout spacing

ColumnLayout supports two properties which are used to put space between columns and rows. These are outlined in the hgap property for space between columns and the vgap property for space between rows. To provide spacing around the ColumnLayout its containing [[WPanel]] may have a [[Margin]].

The default for any ColumnLayout is to not apply any space between columns. Any required space must be specified in the UI specification.

## UI Properties

The following are the properties of ColumnLayout which are available for manipulation within an application and which have a UI consequence.

### The hgap property

This property specifies the space between columns. It is an Integer and is translated as a number of pixels. Half of the hgap is applied as each of a left and right margin to each column except the first and last.

For the first column in a row half of the hgap is applied as a right margin only. For the last column in a row half of the hgap is applied as a left margin only. This makes the first and last columns slightly wider (half of the hgap) than the other columns. This makes a smaller difference than any alternative which would result in one column being a whole hgap wider than the other columns leading to greater visual disparity.

![hgap space between columns](img/ColumnLayout-hgap.png)

### The vgap property

This property specifies the space between rows in a ColumnLayout and has effect only if the number of components added to the ColumnLayout is greater than the specified number of columns. It is an Integer and is translated as a number of pixels. The vgap is applied as a margin to the top of each row of columns excluding the first.

![vgap space between rows](img/ColumnLayout-vgap.png)


![A ColumnLayout with both hgap and vgap](img/ColumnLayout-hgapvgap.png)

### Properties of columns

These properties are identical to those of [[WColumn]].

#### The align property.

This property determines how the components added to the ColumnLayout will be presented in the UI.

Available settings for this property are:

* LEFT (default) in which components in a column are left aligned relative to the column;
* RIGHT in which components in a column are right aligned relative to the column;
* CENTER in which components in a column are center aligned relative to the column.

![Column Alignment](img/ColumnLayout-align.png)

#### The width property

This property indicates how wide the column should be. This is indicated as a positive Integer and is translated as a percentage of the available width (the width of the notional content box of the parent container).

![Column Width](img/ColumnLayout-width.png)

If the total width of all columns in a columnLayout is greater than 100 then all columns from the one which sends the width over 100% will wrap. This is considered an error state.
![Total Column Width exceeds 100](img/ColumnLayout-excessWidth.png)

There is no default for column width. The percentage width of all columns in a ColumnLayout must be explicitly specified in the UI specification. If a hgap is used to separate columns then the actual width of the columns will be slightly smaller than the specified width.

The width is translated as a percentage to cope with the many variables which determine the user's viewport size. This makes columns a better structural layout element than would be the case if absolute widths were used and a more rigid structural layout than [[FlowLayout|WPanel FlowLayout]].

## Empty Cells

A ColumnLayout may contain empty cells. These cells are produced when a WComponent is added to a ColumnLayout but that WComponent has no output into the XML. This may be because the WComponent has no UI consequence or because it is or yet available to the UI.

In this case the column produced by the cell will exist in the UI and will have the appropriate width and hgap (if any) for that column.

![Empty content cells creating spaces in columns](img/ColumnLayout-emptyCells.png)

## Related Components

* [[WPanel]]
* [[BorderLayout|WPanel BorderLayout]]
* [[FlowLayout|WPanel FlowLayout]]
* [[GridLayout|WPanel GridLayout]]
* [[ListLayout|WPanel ListLayout]]

## Further information

* [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/ColumnLayout.html);
* [SchemaDoc](https://bordertech.github.io/wcomponents/schema/panel_xsd.html);
* [[List of WComponents]].
