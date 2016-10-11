WRow is a component for laying out a set of columns. It is merely a container for those columns. The [[WColumn]] components of a WRow may be adjusted within an application dependent upon the current UI needs. This makes WRow somewhat more flexible than a [[ColumnLayout|WPanel ColumnLayout]] of [[WPanel]].

Columns within a WRow may have their relative width and content alignment set. See the documentation of [[WColumn]] for more detail.

<!-- TOC depthFrom:2 depthTo:4 withLinks:1 updateOnSave:0 orderedList:0 -->

- [Spacing rows and columns](#spacing-rows-and-columns)
	- [The hgap property](#the-hgap-property)
		- [Calculating hgap](#calculating-hgap)
- [Responsive design](#responsive-design)
	- [Using in-built responsive design](#using-in-built-responsive-design)
	- [Custom responsive design](#custom-responsive-design)
- [Related components](#related-components)
- [Further information](#further-information)

<!-- /TOC -->

## Spacing rows and columns

WRow is a [[marginable|Margin]] component.

[[WColumn]]s may be separated using the `hgap` property. There is no default space applied between columns in a WRow. If your UI requires column spacing then it must be explicitly stated for each WRow.

### The hgap property

This property specifies the horizontal space between columns in the row. Half of the `hgap` is applied as each of the left and right of each column except the first and last. For the first column in a row half of the `hgap` is applied only to the right. For the last column in a row half of the `hgap` is applied only to the left. This makes the first and last columns slightly wider (half of the hgap) than the other columns (if the column widths are all equal).

#### Calculating hgap

From WComponents 1.1.4 onwards the `vgap` will be applied as described in [[Theme intra component spacing]]. The `hgap` class values are applied to the WRow's `div` element. In WComponents 1.1.3 and before the `hgap` was applied as a number of pixels as inline CSS on _every column_ in the row.

This change was made because by moving the `hgap` from inline CSS to a small set of class attribute values the gaps may be more easily manipulated at the application level. The use of a small set of classes also improves UI consistency and application of a standard style to a suite of applications.

## Responsive design

WRow and [[WColumn]] are used to create a row with columns. This may result in sub-optimal rendering on small screens. There are two ways to overcome this.

### Using in-built responsive design

FOr simple scenarios the inbuilt responsive design opt-in may be used. In this case all columns will become individual rows and will fill the viewport if the view becomes less than a given size (determined to be the exposed pixel width of a large mobile phone). To invoke this use the `setHtmlClass(HtmlClassProperties)` method:

``` java
// given WRow row
row.setHtmlClass(HtmlClassProperties.RESPOND);
```

### Custom responsive design

Customising the responsive design for one's particular interface will almost always give best results. This can be achieved by writing custom CSS and giving the WRow and each of its [[WColumn]]s a custom HTML class name value _or_ fixed id. For more information see [[Adding custom CSS]].

## Related components

  - [[ColumnLayout|WPanel ColumnLayout]]
  - [[WColumn]]

## Further information
  - [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WRow.html);
  - [[Responsive design]];
  - [[List of WComponents]].
