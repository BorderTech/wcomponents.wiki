WRow is a component for laying out a set of columns. It is merely a container for those columns. The [[WColumn]] components of a WRow may be adjusted within an application dependent upon the current UI needs. This makes WRow somewhat more flexible than a [[ColumnLayout|WPanel ColumnLayout]] of [[WPanel]].

[[Columns|WColumn]] within a WRow may have their relative width and content alignment set. See the documentation of [[WColumn]] for more detail.

## Contents

<!-- TOC depthFrom:2 depthTo:4 withLinks:1 updateOnSave:0 orderedList:0 -->

- [Contents](#contents)
- [Why use WRow](#why-use-wrow)
- [Creating WRow](#creating-wrow)
  - [Adding columns](#adding-columns)
  - [Removing columns](#removing-columns)
- [Spacing rows and columns](#spacing-rows-and-columns)
- [Responsive design](#responsive-design)
  - [Using in-built responsive design](#using-in-built-responsive-design)
  - [Custom responsive design](#custom-responsive-design)
- [Related components](#related-components)
- [Further information](#further-information)

<!-- /TOC -->

## Why use WRow

WRow represents a single row which may contain a mutable number of columns. It is useful for creating some layouts but is more restrictive than a completely custom layout (as are all WComponents layouts). WRow (or a number of concurrent WRows) should be used when the [[columns|WColumn]] in the row may be individually hidden, added or removed or have their size or alignment changed based on user actions. If the UI segment being constructed has more than one row containing a set of equivalent columns which do not change based on user context then a [[WPanel]] with [[ColumnLayout|WPanel ColumnLayout]] _may_ be more appropriate.

## Creating WRow

WRow has two constructors, the default constructor creates a row with no space between columns. The alternate takes a [[Size]] argument which is used as the basis of the [space between columns](#spacing-rows-and-columns).

``` java
WRow gaplessRow = new WRow();
// separate columns using Size:
WRow rowWithGaps = new WRow(Size.MEDIUM);
```

### Adding columns

Columns are added to WRow using WColumn.

``` java
// With WRow row and WColumn column:
row.add(column);
```

### Removing columns

Columns may be removed from a WRow. This is different from ColumnLayout in which the number of columns is immutable.

``` java
// With WRow row and WColumn column:
row.remove(column);
```

## Spacing rows and columns

WRow is a [[marginable|Margin]] component. [[Margin]] may, therefore, be used to separate sibling rows. In many circumstances it's may be more appropriate to set a default space between sibling WRows in a [[theme|Creating a theme]] or as [[custom CSS|Adding custom CSS]].

There is no default space applied between [[columns|WColumn]] in a WRow. [[WColumn]]s may be separated using the `gap` property which may only be specified on instantiation of a WRow using the constructor `new WRow(Size)`.

``` java
// Given Size GAP:
WRow rowWithGaps = new WRow(GAP);
```

For more information regarding the application of the [[Size]] enum to gaps see [[Theme intra component spacing]]. 

## Responsive design

WRow and [[WColumn]] are used to create a row with columns. This may result in sub-optimal rendering on small screens. There are two ways to overcome this.

### Using in-built responsive design

For simple scenarios the in-built responsive design opt-in may be used. In this case all columns will become individual rows and will fill the viewport if the view becomes less than a given size (determined to be the exposed pixel width of a large mobile phone). To invoke this use the `setHtmlClass(HtmlClassProperties)` method:

``` java
// given WRow row
row.setHtmlClass(HtmlClassProperties.RESPOND);
```

### Custom responsive design

Customising the responsive design for one's particular interface will almost always give best results. This can be achieved by writing custom CSS and giving the WRow and each of its [[WColumn]]s a [[custom HTML class name value|WComponents HTML class property]] _or_ [[fixed id|WComponents ID property]]. For more information see [[Adding custom CSS]].

## Related components

- [[WColumn]]
- [[ColumnLayout|WPanel ColumnLayout]]

## Further information

- [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WRow.html);
- [[List of WComponents]].
