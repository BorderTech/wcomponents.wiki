BorderLayout is used to arrange content in a [[WPanel]] into up to five segments based on compass points. Each WComponent added to the BorderLayout occupies one point in the layout.

## Diagram information
In the diagrams illustrating the various settings for BorderLayout the BorderLayout content is comprised of [[WPanel]]s each of which has a border; this is done to provide easy recognition of the area boundaries.

![A Simple BorderLayout](img/BorderLayout.png)

## Using BorderLayout

BorderLayout is a layout which was inherited from JAVA desktop UI frameworks and is rarely used even there. There are very few circumstances where a BorderLayout is intrinsically useful. The most common use case for a BorderLayout is to implement only EAST and WEST to have a line of components where some controls are left aligned and some are right such as the button collection illustrated below.

![Example BorderLayout used for a button bar](img/BorderLayout-buttonbar.png)

### Using BorderLayout for page structure

BorderLayout provides a top and bottom container and a central section containing two narrow containers and one wide container. It could be considered, therefore, that it would be ideal for constructing a routine three column interface with a header, navigation bar, content, side bar and footer. The flexibility of the column widths in a BorderLayout make this less than ideal. Even if your layout conformed with the initial proportions of 25%:50%:25% WEST:CENTER:EAST the flexible nature of the layout means that the final layout may vary from view to view within a single application.

### Default layout alignment

BorderLayout is a flexible but predetermined content layout mechanism, therefore it has few options for styling. The space between the NORTH cell and following cell(s), the SOUTH cell and preceding cells(s) and between each of the WEST, CENTER and EAST cells are able to be specified.

The content of all cells in the grid is vertically aligned to the top of the cell (NORTH, SOUTH) or row of cells (WEST, CENTER, EAST).

All content is left aligned except in the EAST cell which is right aligned.

### Concerning BorderLayout spacing

BorderLayout supports two properties which are used to put space between cells as described above. These are outlined in the hgap property for space between WEST, CENTER and EAST cells and the vgap property for space between the NORTH cell and any following cells and the SOUTH cell and any preceding cells. There is no facility intrinsic to a BorderLayout to place spacing around the BorderLayout (between the BorderLayout and its surrounding elements. BorderLayout is, however, a layout mechanism for [[WPanel]] and [[WPanel]] has support for setting margins which will apply any required space.

The default for any BorderLayout is to not apply any space between cells. Any required space must be specified in the UI specification.

### Cell Width

BorderLayout cells have width determined in the theme but this is influenced by the content and the browser calculations. The default widths are:

* NORTH and SOUTH are 100% of width of the content box of the parent container;
* each of the cells in the middle row are allowed to flex constrained by:
  * If only one cell is in the middle row it will occupy 100% of the row;
  * If all three rows of the middle cell are present then WEST:CENTER:EAST has a flex start proportion of 1:2:1 but any cell may grow to fit its content;
  * if CENTER is not present but both EAST and WEST are present then they start with a proportion of 1:1 but a cell with wide content may grow to more than 50% if the other cell has narrow content; and
  * if CENTER and exactly one of EAST or WEST are present then the CENTER:OTHER start proportion is 3:1.

## UI Properties

The following are the properties of BorderLayout which are available for manipulation within an application and which have a UI consequence.

### The hgap property

This property specifies the horizontal space between WEST, CENTER and EAST. It is an Integer and is translated as a number of pixels. Half of the hgap is applied to the right of WEST and the left of EAST and to any side of CENTER adjacent to an output WEST or EAST.

![hgap space between BorderLayout cells](img/BorderLayout-hgap.png)

### The vgap property

This property specifies the space between the NORTH cell and following cells and the SOUTH cell and preceding cells. It is an Integer and is translated as a number of pixels. The vgap is applied as a margin to the bottom of the NORTH cell and the top of the SOUTH cell. When NORTH and SOUTH are the only cells in the BorderLayout the hgap collapses so that the space between the cells is hgap rather than 2 × hgap.

![vgap space between BorderLayout cells](img/BorderLayout-vgap.png)


![a BorderLayout with hgap and vgap](img/BorderLayout-hgapvgap.png)

## Empty Cells

A BorderLayout may contain empty cells. These cells are produced when a WComponent is added to a BorderLayout but that WComponent has no output into the XML. This may be because the WComponent has [[no UI consequence|WComponents without UI artefacts]]  or because it is not yet available to the UI.

In this case the cell will be output to the UI but will be empty. If the missing cells are any (but not all) of WEST, CENTER and EAST then the width of those cells present is modified as explained in content width above.

It would be extremely unusual to specify a BorderLayout which did not contain at least two of WEST, CENTER and EAST. A BorderLayout containing zero or one of these is similar in appearance to a vertical [[FlowLayout|WPanel FlowLayout]] but has slightly more weight in the page source and DOM tree.

BorderLayout with missing cells:

* No NORTH

  ![No NORTH](img/BorderLayout-noNorth.png)

* No SOUTH

  ![No SOUTH](img/BorderLayout-noSouth.png)

* No WEST

  ![No West](img/BorderLayout-noWest.png)

* No CENTER

  ![No CENTER](img/BorderLayout-noCenter.png)

* No WEST, CENTER or EAST

  ![No WEST, CENTER or EAST](img/BorderLayout-noMiddle.png)

* Only WEST and EAST

  ![Only WEST and EAST](img/BorderLayout-EastWest.png)

## Related Components

* [[WPanel]]
* [[ColumnLayout|WPanel ColumnLayout]]
* [[FlowLayout|WPanel FlowLayout]]
* [[GridLayout|WPanel GridLayout]]
* [[ListLayout|WPanel ListLayout]]

## Further information

* [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/BorderLayout.html);
* [SchemaDoc](https://bordertech.github.io/wcomponents/schema/panel_xsd.html);
* [[List of WComponents]].