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

#### Inconsistent spacing due to "empty" cells

If a ColumnLayout contains a WComponent which is not included in the current render then it will contain an empty cell for that WComponent. These genuinely empty cells are output into the HTML so as to maintain the expected arrangement of rows and columns. 

If any [[WComponents without UI artefacts]] are added _directly_ to the ColumnLayout each of these will occupy a cell. The cell is not empty and a wrapper element is added to the HTML output but that wrapper element _will_ be empty. 

In both of these cases the empty grid cells may cause unusual or erroneous layout issues.

## UI Properties

The following are the properties of ColumnLayout which are available for manipulation within an application and which have a UI consequence.

### The hgap property

This property specifies the space between columns. It is an Integer and is translated as a number of pixels. Half of the `hgap` is applied as each of a left and right margin to each column except the first and last.

For the first column in a row half of the `hgap` is applied as a right margin only. For the last column in a row half of the `hgap` is applied as a left margin only. This makes the first and last columns slightly wider (half of the hgap) than the other columns. This makes a smaller difference than any alternative which would result in one column being a whole `hgap` wider than the other columns leading to greater visual disparity.

![hgap space between columns](img/ColumnLayout-hgap.png)

If `hgap` is not set within the application the columns will abut each other unless [[custom CSS|Adding custom CSS]] is used to separate them.

### The vgap property

This property specifies the space between rows in a ColumnLayout and has effect only if the number of components added to the ColumnLayout is greater than the specified number of columns. It is an Integer and is translated as a number of pixels. The `vgap` is applied as a margin to the top of each row of columns excluding the first.

If `vgap` is not set within the application the rows will abut each other unless [[custom CSS|Adding custom CSS]] is used to separate them.

![vgap space between rows](img/ColumnLayout-vgap.png)

![A ColumnLayout with both hgap and vgap](img/ColumnLayout-hgapvgap.png)

### UI Properties of columns.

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

There is no default for column width. The percentage width of all columns in a ColumnLayout must be explicitly specified in the UI specification. If a `hgap` is used to separate columns then the actual width of the columns will be slightly smaller than the specified width.

The width is translated as a percentage to cope with the many variables which determine the user's viewport size. This makes columns a better structural layout element than would be the case if absolute widths were used and a more rigid structural layout than [[FlowLayout|WPanel FlowLayout]].

Column width for any or all columns may be set to `0` when creating a ColumnLayout. This will then not set a specific width for that column. One would use this in conjunction with a [[htmlClass|WComponents HTML class property]] set on the containing [[WPanel]] and [[custom CSS|Adding custom CSS]] to set the column widths. This is particularly useful for creating responsive UIs.


##### Example with undefined widths

An outer layout for an application may require three columns in a ColumnLayout but we want granular control over when columns collapse.

``` java
// Set up a 3 column ColumnLayout with 'undefined' column widths.
WPanel panel = new WPanel();
panel.setHtmlClass("outer-columns");
panel.setLayout(new ColumnLayout(new int[]{0, 0, 0});
```

One could then use CSS such as the following to style the columns (so much easier to write in Sass!).

``` css
.outer-columns > .columnLayout > .row > .cell {
  width: 20%
}

.outer-columns > .columnLayout > .row > .cell:first-child {
  width: 50%
}

.outer-columns > .columnLayout > .row > .cell:last-child {
  width: 30%
}

.outer-columns > .columnLayout > .row + .row {
  margin-top: 0.5em
}

@media only screen and (max-width: 1000px) {
  .outer-columns > .columnLayout > .row > .cell {
    display: block;
    width: 100%;
    text-align: left;
  }
  .outer-columns > .columnLayout > .row > .cell + .cell {
    margin-top: 0.25em;
  }
}
```

## Empty Cells

A ColumnLayout may contain empty cells. These cells are produced when a WComponent is added to a ColumnLayout but that WComponent has no output into the XML. This may be because the WComponent has [[no UI consequence|WComponents without UI artefacts]] or because it is not yet available to the UI.

In this case the column produced by the cell will exist in the UI and will have the appropriate width and hgap (if any) for that column. It will, however, be empty.

![Empty content cells creating spaces in columns](img/ColumnLayout-emptyCells.png)

## Related Components

* [[WPanel]]
* [[BorderLayout|WPanel BorderLayout]]
* [[FlowLayout|WPanel FlowLayout]]
* [[GridLayout|WPanel GridLayout]]
* [[ListLayout|WPanel ListLayout]]
* [[WRow]] and [[WColumn]]

## Further information

* [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/ColumnLayout.html);
* [SchemaDoc](https://bordertech.github.io/wcomponents/schema/panel_xsd.html);
* [[List of WComponents]].