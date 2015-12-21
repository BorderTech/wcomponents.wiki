WRow is a component for laying out a set of columns. It is merely a container for those columns. The [[WColumn]] components of a WRow may be adjusted within an application dependent upon the current UI needs. This makes WRow somewhat more flexible than a [[ColumnLayout|WPanel ColumnLayout]] of [[WPanel]].

Columns within a WRow may have their relative width and content alignment set. See the documentation of [[WColumn]] for more detail.

## Spacing rows and columns

WRow is a [[marginable|Margin]] component.

[[WColumn]]s may be separated using the `hgap` property. There is no default space applied between columns in a WRow. If your UI requires column spacing then it must be explicitly stated in the UI specification for each WRow.

### The hgap property

This property specifies the horizontal space between columns in the row. It is an Integer and is translated as a number of pixels. Half of the `hgap` is applied as each of a left and right margin to each column except the first and last.

For the first column in a row half of the `hgap` is applied as a right margin only. For the last column in a row half of the `hgap` is applied as a left margin only. This makes the first and last columns slightly wider (half of the hgap) than the other columns. This makes a smaller difference than any alternative which would result in one column being a whole `hgap` wider than the other columns leading to greater visual disparity.

## Related components

* [[ColumnLayout|WPanel ColumnLayout]]
* [[WColumn]]

## Further information

* [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WRow.html);
* [SchemaDoc](https://bordertech.github.io/wcomponents/schema/row_xsd.html);
* [[List of WComponents]].
