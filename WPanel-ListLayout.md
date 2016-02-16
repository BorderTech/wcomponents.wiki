ListLayout is a content layout model for [[WPanel]]. It produces a list where each WComponent added to the ListLayout forms one list item. Ordered and unordered lists are able to be made using ListLayout. Lists may be vertical or horizontal and unordered lists have a choice of item dividers.

## WList
WList is a special purpose WComponent for making lists from a repeated component. For all design purposes it is identical to ListLayout and the XML output is identical. WList is a specific form of [[WRepeater]] and each item in the list is an instance of the [[WRepeater]]'s repeated component.

## Default layouts

The properties of a ListLayout which effect the rendering are the `Type` property, spacing properties `hgap` and `vgap`, and the `alignment` property.

The `ordered` property is used to create an ordered list. This is a semantic rather than stylistic property: an ordered list should be used only (and whenever) the order of items in a list is meaningful and incremental.

### Concerning ListLayout spacing

ListLayout supports two properties which are used to put space between components in the list. These are outlined in the `hgap` property and the `vgap` property below. To place space around the ListLayout use its containing [[WPanel]] [[Margin]].

The default space between list items depends upon the list `type` and `alignment` and is determined by the user agent for vertical lists and the theme for `FLAT` lists. Any alteration to the default spaces must be specified in the UI specification.

#### Inconsistent spacing due to "empty" cells

If a ListLayout contains a WComponent which is not included in the current render then it will contain an empty cell for that WComponent. These genuinely empty cells are not output into the HTML and have no effect on the list or the inter-component spacing. 

If any [[WComponents without UI artefacts]] are added _directly_ to the ListLayout each of these will occupy a cell. The cell is not empty and a wrapper element is added to the HTML output but that wrapper element _will_ be empty. In this case the the empty list items:

* may cause unusual or erroneous layout issues; and
* _will_ have a marker unless Separator.NONE is specified; and
* _will_ cause a significant accessibility issue.

### Stylistic interactions with WPanel type

ListLayout is a layout style for [[WPanel]] and can, therefore, be applied to a [[WPanel]] of any type. Since the [[WPanel]] type property has style implications there are some combinations of these properties which result in the list markers appearing outside of the styled panel. This is the normal behaviour of a list with markers. Examples of these are provided in the appendix to this page.

## UI Properties

The following are the properties of ListLayout which are available for manipulation within an application and which have a UI consequence.

### The type property

The `type` property determines the overall display model for a list. Available settings for this property are:

* VERTICAL in which the list is displayed vertically with each item in the list occupying the full width of the parent container

  ![ListLayout Type VERTICAL](img/ListLayout-dot.png)

* FLAT in which the list items are arranged horizontally and each item occupies only as much space as it needs. The item will compress down to its largest non-wrappable element

  ![ListLayout Type FLAT](img/ListLayout-flat-dot.png)

* STRIPED in which the list is vertical and every second item has a background highlight

  ![ListLayout Type STRIPED](img/ListLayout-striped-bar.png)

### The align property

This property determines how the alignment of the list will be presented in the UI.

Available settings for this property are:

* LEFT in which the list is left aligned relative to the parent container;

  ![ListLayout align LEFT](img/ListLayout.png)

  ![FLAT ListLayout align LEFT](img/ListLayout-flat-left.png)

* RIGHT in which the list is right aligned relative to the parent container;

  ![ListLayout align RIGHT](img/ListLayout-right.png)

  ![FLAT ListLayout align RIGHT](img/ListLayout-flat-right.png)

* CENTER in which the list is center aligned relative to the parent container.

  ![ListLayout align CENTER](img/ListLayout-center.png)

  ![FLAT ListLayout align CENTER](img/ListLayout-flat-center.png)

### The separator property

This property is used to indicate the type of separator (if any) to be used between items in a horizontal list or as markers for each item in a vertical list. The default for this property is to have no separator. If the ordered property is set to make an ordered list then the list markers are fixed in the theme but may be switched off by not setting the separator property.

The default for this setting is to have no marker even for a normal bullet list. Therefore if your design requires item markers for any list this must be explicitly indicated in the UI specification.

* No Separators

  ![ListLayout no separator](img/ListLayout.png)

  ![FLAT ListLayout no separator](img/ListLayout-flat-left.png)

* Dot Separators

  ![ListLayout dot separator](img/ListLayout-dot.png)

  ![FLAT ListLayout dot separator](img/ListLayout-flat-dot.png)

* Bar Separators

  ![ListLayout bar separator](img/ListLayout-bar.png)

  ![FLAT ListLayout bar separator](img/ListLayout-flat-bar.png)

### The ordered property

This property is used to indicate whether the list is an unordered list (default, not set) or an ordered list. If this property is not set then the list will be constructed in a HTML OL element, otherwise it will be a HTML UL element.

If the list is ordered then the separator property will be ignored unless it is NONE and all lists will be numbered as per the user agent default ordering system.

When the list is ordered and the type is FLAT and the separator is not NONE then the list will be ordered using a generic counter consisting of the incremental count integer followed immediately by a FULL STOP (".") character.

#### Ordered Lists

* A normal ordered list

  ![Ordered list](img/ListLayout-ordered.png)

* A STRIPED ordered list

  ![Striped ordered list](img/ListLayout-striped-ordered.png)

* A FLAT ordered list:

  ![Flat ordered list](img/ListLayout-ordered-flat.png)

### Spacing properties

ListLayout has two properties used to specify the space between elements. Only one of these will apply to any given layout: if the layout produces a flat list then hgap is used; otherwise vgap is used.

These properties are specified in pixels. For commonly used spacing and the spacing which is part of the theme see Common layout spacing.

#### The hgap property

This property specifies the space between components within the ListLayout and has effect only if the type property is FLAT. It is an Integer and is translated as a number of pixels. The hgap is applied as a margin to the left of each component cell in the list excluding the first. If the ListLayout components wrap the left margin is still applied. No attempt is made to calculate wrap points and allow for this.

![ListLayout with hgap](img/ListLayout-hgap.png)

#### The vgap property

This property specifies the space between components within the ListLayout and has effect only if the type property is not FLAT. It is an Integer and is translated as a number of pixels. The vgap is applied as a margin to the top of each component cell in the list excluding the first.

![ListLayout with vgap](img/ListLayout-vgap.png)

## Empty Cells and hidden components

A ListLayout may contain empty cells. These cells are produced when a WComponent is added to a ListLayout but that WComponent has no output into the XML. This may be because the WComponent has no UI consequence or because it is or yet available to the UI. If the WComponent is not yet available to the UI then the cell is not output into the flow and has no UI consequence.

If the WComponent is present in the XML but [[does not have a UI consequence|WComponents without UI artefacts]] (such as an [[WAjaxControl]] or [[WSubordinateControl]]) or is in a hidden state then the item for that component will be present in the list. The cell will be empty but will have a marker (unless separator is `NONE`) and any `hgap` or `vgap` will be applied. This may result in inconsistent spacing between the visible components in the list.

If you specify a ListLayout or WList you should check the markers and spacing between components to ensure that the developer has not done this.

## Related Components

* [[WPanel]]
* [[BorderLayout|WPanel BorderLayout]]
* [[ColumnLayout|WPanel ColumnLayout]]
* [[FlowLayout|WPanel FlowLayout]]
* [[GridLayout|WPanel GridLayout]]
* [[WRepeater]]

## Further information

* [JavaDoc for ListLayout](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/ListLayout.html);
* [JavaDoc for WList](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WList.html);
* [SchemaDoc](https://bordertech.github.io/wcomponents/schema/panel_xsd.html);
* [[List of WComponents]].