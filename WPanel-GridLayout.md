GridLayout is used to arrange content in a [[WPanel]] into a grid. The number of rows and/or columns in the grid is specified and each WComponent added to the GridLayout occupies one cell in the grid.

The width of cells in the grid is determined by the number of columns in the grid and each cell will have the same width.

## Diagram information
In the diagrams illustrating the various settings for GridLayout the GridLayout content is comprised of WPanels each of which has a border; this is done to provide easy recognition of the cell boundaries.

![A Simple GridLayout](img/GridLayout.png)

## Calculating the grid
The number of columns or the number of rows may be individually specified or specified together but **at least one** of these **must** be specified. If the number of columns is specified then this is used to determine the columns in the grid. If the number of columns is not specified it is calculated by dividing the number of cells by the specified number of rows.

The width of grid cells is determined by the number of columns in the grid. If, however, a hgap is specified then the first and last cells in each row in the grid will be half of this hgap wider than the other cells in the grid. This is done to minimise the variation between the width of the cells at the extremities of the grid and those within the grid.

## Default layout GridLayout

GridLayout is a rigid predetermined content layout mechanism, therefore it has few options for styling. Only the space between rows of cells and cells within a row is available for manipulation. The content of all cells in the grid is vertically aligned to the top of the row of cells. Each cell in the grid is left aligned by default.

### Concerning GridLayout spacing

GridLayout supports two properties which are used to put space between cells and rows of cells. These are outlined in the hgap property for space between cells and the vgap property for space between rows of cells. To put space around a GridLayout use its containing [[WPanel]] [[Margin]].

The default for any GridLayout is to not apply any space between cells or rows of cells. Any required space must be specified in the UI specification.

### Inconsistent spacing due to "empty" cells

If a GridLayout contains a WComponent which is not included in the current render then it will contain an empty cell for that WComponent. These genuinely empty cells are output into the HTML so as to maintain the expected arrangement of the grid. 

If any [[WComponents without UI artefacts]] are added _directly_ to the GridLayout each of these will occupy a cell. The cell is not empty and a wrapper element is added to the HTML output but that wrapper element _will_ be empty. 

In both of these cases the empty grid cells may cause unexpected, unusual or erroneous layout issues.

## UI Properties

The following are the properties of GridLayout which are available for manipulation within an application and which have a UI consequence.

### The hgap property

This property specifies the horizontal space between cells in a row. It is an Integer and is translated as a number of pixels. Half of the hgap is applied as each of a left and right margin to each cell except the first and last.

For the first cell in a row half of the hgap is applied as a right margin only. For the last cell in a row half of the hgap is applied as a left margin only. This makes the first and last cells slightly wider (half of the hgap) than the other cells. This makes a smaller difference than any alternative which would result in one cell being a whole hgap wider than the other cells leading to greater visual disparity.

![hgap space between grid cells](img/GridLayout-hgap.png)


### The vgap property

This property specifies the space between rows of cells in a GridLayout. It is an Integer and is translated as a number of pixels. The vgap is applied as a margin to the top of each row of cells excluding the first.

![vgap space between rows](img/GridLayout-vgap.png)

![A GridLayout with both hgap and vgap]](img/GridLayout-hgapvgap.png)

## Empty Cells

A GridLayout may contain empty cells. These cells are produced when a WComponent is added to a GridLayout but that WComponent has no output into the XML. This may be because the WComponent has no [[UI consequence|WComponents without UI artefacts]] or because it is not yet available to the UI.

In this case the cell will be output to the UI and will have the appropriate width, `hgap` and `vgap` (if any) but will be empty. This is done to maintain the requested grid formation. The addition of such components to a GridLayout may result in unexpected or erroneous rendering.

![Empty content cells creating spaces in the GridLayout](img/GridLayout-emptyCells.png)

## Related Components

* [[WPanel]]
* [[BorderLayout|WPanel BorderLayout]]
* [[ColumnLayout|WPanel ColumnLayout]]
* [[FlowLayout|WPanel FlowLayout]]
* [[ListLayout|WPanel ListLayout]]

## Further information

* [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/GridLayout.html);
* [SchemaDoc](https://bordertech.github.io/wcomponents/schema/panel_xsd.html);
* [[List of WComponents]].