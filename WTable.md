WTable is used to create tables. Tables must only be used to layout **tabular data**. It is generally an error to use a table to lay out a navigation system (see [[WMenu]] or [[ListLayout|WPanel ListLayout]]) or form controls (see [[WFieldLayout]]).

<!-- TOC depthFrom:2 depthTo:4 withLinks:1 updateOnSave:0 orderedList:0 -->

- [A screenshot of a WTable](#a-screenshot-of-a-wtable)
- [HTML output](#html-output)
- [Positioning a table](#positioning-a-table)
- [Margins](#margins)
- [Table column and row headings](#table-column-and-row-headings)
	- [Hiding column headings](#hiding-column-headings)
- [Optional functional aspects of WTable](#optional-functional-aspects-of-wtable)
	- [Table row selection](#table-row-selection)
		- [Single selection](#single-selection)
		- [Multiple selection](#multiple-selection)
		- [Select all/none controls](#select-allnone-controls)
		- [Reflecting the state of row selection](#reflecting-the-state-of-row-selection)
		- [Select all/none acts only on rows](#select-allnone-acts-only-on-rows)
		- [Local select all/none controls for "nested" rows](#local-select-allnone-controls-for-nested-rows)
	- [Row expansion](#row-expansion)
		- [Modes for row expansion](#modes-for-row-expansion)
		- [Expand/Collapse all controls](#expandcollapse-all-controls)
	- [Table pagination](#table-pagination)
		- [Modes for pagination](#modes-for-pagination)
		- [User selectable rows per page](#user-selectable-rows-per-page)
		- [Positioning the pagination controls](#positioning-the-pagination-controls)
	- [Table data sorting](#table-data-sorting)
		- [Specify sort order for all data tables](#specify-sort-order-for-all-data-tables)
		- [Modes for sorting](#modes-for-sorting)
	- [Table actions](#table-actions)
		- [Table actions illustrative example](#table-actions-illustrative-example)
- [UI Properties](#ui-properties)
	- [The caption property](#the-caption-property)
	- [The striping property](#the-striping-property)
	- [The separators property](#the-separators-property)
		- [Table borders](#table-borders)
	- [The type property](#the-type-property)
	- [The hidden property](#the-hidden-property)
- [UI Properties of columns](#ui-properties-of-columns)
	- [The width property](#the-width-property)
	- [The align property](#the-align-property)
	- [The sortable property](#the-sortable-property)
- [UI Properties of rows](#ui-properties-of-rows)
	- [The unselectable property](#the-unselectable-property)
	- [The selected property](#the-selected-property)
- [Related Components](#related-components)
- [Further information](#further-information)

<!-- /TOC -->

## A screenshot of a WTable

The following screenshot is of a simple WTable:

![Screenshot of a simple WTable](img/WTable.png)

The following screenshot is of a WTable with all available options enabled; this is not necessarily a typical WTable:

![Screenshot of a WTable with all options](img/WTable-all.png)

## HTML output

WTable outputs a HTML div Element containing a HTML table Element. The div is used to provide cross-user-agent support for horizontal scrolling of wide tables and for placing error messages.

A WTable must not be placed in the content of WComponents which must only [[contain phrasing content|WComponent content models]].

The column headers and any specified row select all/none control or row expand/collapse all control are placed in a thead element. The column headers are placed in th elements. The column header may contain any other WComponents appropriate to a table column header. A column header must not, therefore, contain [[WHeading]]; [[WSkipLinks]]; or [[WPanel]] of types `HEADER`, `FOOTER`, `CHROME` or `ACTION`.

The table content is placed in a tbody element consisting of tr element(s) which contain 0-1 th element and the td elements for the data. The table data may consist of any other WComponent appropriate to displaying or interacting with **tabular data**.

## Positioning a table

As a rule of thumb a WTable should be directly added to any of the following only:

* the [[WApplication]];
* a [[WPanel]] or a layout component of [[WPanel]];
* a [[WColumn]] or column of a [[ColumnLayout|WPanel ColumnLayout]]
* the content of a [[WCollapsible]]; or
* another WTable.

## Margins

WTable is a [[marginable|Margin]] component.

## Table column and row headings

The content of a table column or row heading is inserted into a HTML `th` element as described above. The HTML `th` element specification was changed from HTML4.01 to HTML5 and now allows flow content but no `header`, `footer`, HEADING content or SECTIONING content elements. This change will result in an false-negative if a WComponents application's transformed output is tested against a validator which uses a HTML4.01 DTD or XHTML1.0 Schema so don't do this!

In addition a row heading **does not** have to be the first child of a `tr` element. The specification and [algorithm for processing rows](https://html.spec.whatwg.org/multipage/tables.html#algorithm-for-processing-rows) are both very clear and straight-forward on this point. They are also a **lot** of fun to read so I recommend you read the whole [table processing model](https://html.spec.whatwg.org/multipage/tables.html#processing-model-2).

### Hiding column headings

A column heading may be hidden on page load. This is done by specifying the WTable's header's hidden property to be `true`. If set `true` the column headings will be moved out of the viewport but will still be available to assistive technologies. This is **strongly discouraged** since your table should **always** provide **all** users with information as to the data presented. _This property is under review and may be removed in future releases_.

Column headings must not be hidden if the table implements sorting (as the column heading is the sort control) _or_ has multiple row selection with `selectAll` set to `CONTROL` (as the select all/none control is in the heading row).

## Optional functional aspects of WTable

A WTable may provide support for any combination of the following:

* row selection, either single or multiple;
  * If multiple row selection then select all/none controls similar to [[WSelectToggle]];
* row expansion;
  * may include expand all/collapse all controls similar to [[WCollapsibleToggle]];
  * may show sub rows indented using `type` `HEIRARCHIC` or inline with the parent columns;
* pagination;
* data sorting against a single column; and
* table actions which are linked with row selection and may be confined to selection parameters.

### Table row selection

Any WTable may be configured so that the user may select 0-1 (single row) or 0...n (multiple row) of n rows. The row itself is the selected item so clicking on any part of a row which is not itself an interactive element will select the row. When row selection is enabled any given row may be marked as `unselectable`.

Row selection is used in combination with table actions to provide a mechanism to undertake specific activities based on the number of rows selected.

#### Single selection

When single selection is specified selecting a row will automatically deselect the previously selected row (if any). The rows are analogous to a set of radio buttons and may be navigated using the arrow keys. The row selection indicator is a decoration which appears similar to a radio button and the selected state of the row is indicated in a manner equivalent to the appearance of a selected radio button.

![Table with single row selection](img/WTable-selection-single.png)

#### Multiple selection

When multiple selection is specified selecting a row will not automatically deselect the previously selected row(s). The rows are analogous to a set of check boxes. The row selection indicator is a decoration which appears similar to a check box and the selected state of the row is indicated in a manner equivalent to the appearance of a selected check box. Unlike a set of check boxes though selectable rows may be navigated by the keyboard using the arrow keys.

![Table with multiple row selection](img/WTable-selection-multi.png)

#### Select all/none controls

If `MULTIPLE` selection is enabled and the current table view (for example if pagination is enabled) contains at least one selectable row then the table may be given a set of controls to allow the user to select or deselect all visible rows. This control is analogous to [[WSelectToggle]] and is able to appear in the same forms:

* TEXT which consists of two controls, one to select all and one to deselect all rows. This control is placed above the column headers and aligned to the left of the table.

  ![Table with multiple row selection and select all as text](img/WTable-selection-multi-text.png)

* CONTROL which consists of a single tri-state check box analog which toggles through the selected states and the state of which indicates whether all, some or none of the rows are selected. This control is placed in the table header along-side the column headers in the column header for the selected state reflection indicator.

  ![Table with multiple row selection and select all as control](img/WTable-selection-multi-control.png)

#### Reflecting the state of row selection

Only _perceptible_ rows are able to have their state changed by the select all/none controls.

If the table has collapsed sub rows or pagination then using select all (for example) will only select those rows visible to the user and the control may be in the "mixed" state. Whilst there are means to overcome this limitation we do not generally allow a user to interact with controls they are not able to perceive as this is somewhat akin to magic.

We do allow a table 'select none' control (or deselection of the control if the property value is `CONTROL`) to deselect "hidden" rows. This is to prevent unexpected behaviour and inconsistency when a table has expandable rows.

When table also has row expansion as well as multiple selection and select all/none controls:
* in client mode all sub rows are present so could be "selectable" by a select toggle;
* in lazy or dynamic mode only the descendants of opened rows are available.

When "select all" is invoked if we allowed hidden rows to be selected:
* in client rows the newly visible rows would be selected;
* in lazy/dynamic mode the newly visible rows would not be selected.

This leads to an inconsistent user experience so we do not _usually_ allow interaction with controls which are not visible.

This can, however, lead to further inconsistency under the following conditions:

1. a row is expanded; then
2. "select all" is invoked so the (now visible) sub row(s) will be selected;
3. the row is then collapsed; then
4. "deselect all" is invoked so the (now hidden) sub row(s) will not be deselected as we do not allow interaction with hidden controls; then
5. the view (or any part of the view containing the table) is refreshed.

If the expand mode is `LAZY` or `DYNAMIC` the closed row does not have children:

* the parent row is then expanded again;
* the table state does not include "selected" for the child rows as they are not present;
* therefore the newly visible rows **will not be selected**.

If the expand mode is `CLIENT` all rows are always present:

* the child rows retain their selected state as they were not deselected by the "deselect all" command since they were hidden (as described above);
* the parent row is expanded again;
* the table does not send its state to the server and the child rows are not changed;
* therefore the newly visible rows **will be selected** which is inconsistent with the above.

To work around this inconsistency we must allow table row selection to **deselect** hidden rows but not **select** them.

#### Select all/none acts only on rows

The select all/none control(s) will only act on selectable rows. If the table contains WCheckBox components their state is unaffected by these controls. A WSelectToggle can adjust the state of WCheckBox components within a WTable and any multi-selectable table rows within its target container.

#### Local select all/none controls for "nested" rows

**New in WComponents 1.0.3**

If a WTable has both `MULTIPLE` row selection **and** row expansion then there is an option to output a local select all/none control in any row which has selectable nested rows. This is done using the method `WTable.setToggleSubRowSelection(final boolean toggleSubRowSelection)`. When this functionality is enabled a controller is placed into the same cell as the row's selected state reflector (note: this is a secondary indicator of the row's selected state, the primary indicator is the row's aria-selected state). This control allows the user to select/deselect the row and its descendant rows. As with the table level select all/none controls select all will only work on _perceptible_ rows whereas select none will work on all available descendant rows.
``` java
// given WTable table with a tree model as sub-row selection depends
// upon the existence of sub-rows...

// the table must have multiple selection to support select all/none.
table.setSelectMode(WTable.SelectMode.MULTIPLE);
// the table must have row expansion and nested rows to have sub-row selection
table.setExpandMode(WTable.ExpandMode.CLIENT); // any mode except NONE will work.
// then to have a selector in each parent row to control the selection if
// that rows descendants.
table.setToggleSubRowSelection(true);
```

### Row expansion

WTable supports multiple levels of sub row.

![Table with sub rows](img/WTable-expand.png)

The appearance of the sub row content relative to its parent row is determined by the WTable's `type` property where the `HIERARCHIC` type will cause a sub row to be indented.

![Table with indented sub rows](img/WTable-expand-hierarchic.png)

A table row with a sub row is expanded or collapsed by interacting with the sub row collapse control button.

#### Modes for row expansion

Table row expansion supports the following [[modes|Ajax modes]]:

* `CLIENT` in which the sub row exists in the original page payload and expansion merely shows it;
* `LAZY` in which the sub row content is fetched only when the row is expanded, if the row is expanded on page load this is the same as `CLIENT`, this mode will replace the whole table and should only be used if the rows are very unlikely to be expanded;
* `DYNAMIC` in which the sub row content is fetched each time the row is expanded.

#### Expand/Collapse all controls

A table with row expansion enabled and with at least one expandable row in the current view may be specified to have a set of expand all/collapse all buttons which are analogous to [[WCollapsibleToggle]].This control is placed in the table header above the column headers and aligned to the right of the table.

![A table's expand all/none controls](img/WTable-expand-all.png)

The expand/collapse all controls will only act on rows which are _perceptible_ to prevent inconsistent behaviour between mode `CLIENT` and the ajax modes.

If the table has more than one level of expandable row and a row which is closed has at least one sub-row which is also expandable then the following could occur when "expand all" is invoked is we allowed the row expansion on hidden rows.

* If the expand mode is `CLIENT`:
  * all rows are present in the UI;
  * expanding hidden rows would expand all descendants of the top level row and **all rows would be expanded**.
* If the expand mode is `LAZY` or `DYNAMIC`:
  * only the sub row(s) of expanded rows are present in the UI
  * expanding all would expand all rows available in the UI;
  * expandable rows which are descendants of previously closed rows were not in the UI at the time the state of the table was reported to the server and therefore could not be marked as expanded;
  * therefore the **newly added expandable rows are collapsed** which is inconsistent with the above.

Further issues would arise if the table also had pagination with mode `CLIENT`. If hidden rows could be expanded then top-level rows on "pages" other than the current page would be expanded showing their descendant rows whilst they themselves remained hidden.

### Table pagination

Pagination allows a large table to be split into sections for easier consumption and improved client performance. It is most appropriate for large data sets such as tabular data returned from search results (imagine getting a table of data after searching for name "Smith"). When specifying table pagination you must specify the appropriate number of rows to return per page. All other aspects of pagination are determined by the results set.

![WTable with pagination](img/WTable-page.png)

If a table has pagination enabled then the table will show pagination controls. The user may change page by interacting with either of the drop down page list or the pagination buttons.

#### Modes for pagination

Table pagination supports the following [[modes|Ajax modes]]:

* `CLIENT` in which the all pages exist in the original page payload and pagination merely changes which page is shown;
* `DYNAMIC` in which the page is changed using AJAX.

#### User selectable rows per page

If a WTable has pagination enabled then it can be configured to allow the user to opt to show a different number of rows per page than the default number. This is done via a dropdown in the pagination controls. The values the user can select are determined by the individual application.

![Table with selectable rows per page](img/WTable-page-rpp.png)

#### Positioning the pagination controls

**New in WComponents 1.0.3**

The pagination controls can be placed above the table, below the table or both. This is controlled by using `WTable.setPaginationLocation(WTable.PaginationLocation location)` and defaults to `AUTO`. The options for `WTable.PaginationLocation `are:
* `AUTO` - the position is determined solely by the theme. In wcomponents-theme this is below the table;
* `TOP` - the pagination controls are placed above the table.
* `BOTTOM` - the pagination controls are placed below the table.
* `BOTH` - the pagination controls are output both above the table and below the table. This is only really useful for tables with a relatively large number of rows.

``` java
// given WTable table ...

// this is the default so would only be used to reset.
table.setPaginationLocation(WTable.PaginationLocation.AUTO);

// put the pagination controls above the table only.
table.setPaginationLocation(WTable.PaginationLocation.TOP);

// put the pagination controls below the table only.
table.setPaginationLocation(WTable.PaginationLocation.BOTTOM);

// put the pagination controls above and below the table.
table.setPaginationLocation(WTable.PaginationLocation.BOTH);
```

### Table data sorting

The data in a table may be sorted by any specified data-bound column. In addition the table may be provided with a mechanism for the user to determine on which column, from a set of predetermined sortable columns, the data should be sorted.

Each sortable column is provided with controls to sort the data on that column. When the column is sorted a control is provided to reverse the sort order on that column. To be technically sortable the column data must conform to a mechanism which allows the data to be sorted, to be sensibly sortable the column should contain text content which a reasonable user could expect to be sortable and for which the order would be reasonably apparent.

It would be reasonable to sort text content alphabetically, for example, numeric content or date content. Sorting icon content, on the other hand, may be technically feasible if each icon has a data-bound value but may be nonsensical to a reasonable user or may not be easily understood by the user.

![A table with sortable columns](img/WTable-sort.png)

If you specify sortable columns you should indicate:

* the sort criterion (even if self evident);
* if the data is not obviously sortable (such as image data) the data relationship and values on which the data should be sorted; and
* which, if any, column should be sorted initially and in which direction.

#### Specify sort order for all data tables

Even if your WTable does not have client enabled column sort you should still specify the data point on which to sort the data and the direction of sort. If the sorted column is not the first data column and the sort is not A-Z alphabetic, 0+ numeric, or most recent first date order you should specify the sort criteria (if any) in the table caption.

#### Modes for sorting

Table sorting supports only [[mode|Ajax modes]] `DYNAMIC`.

### Table actions

A table action is a [[submit button|WButton]] and performs a complete form submission. Unlike a normal [[WButton]], however, a table action may be tied to the state of selected rows in a particular table. The table action can also include a custom message as either a warning (which allows the user to continue the action after confirmation) or an error (which prevents the action) based on a minimum and/or maximum number of rows selected.

A particular action may include a warning under some conditions and an error under others. A table action need not be tied to any row selection condition(s) and table actions are available even if the table does not support row selection. If the table does not support row selection then no conditions should be specified for an action since they will not be able to be met.

![Table with a simple refresh action](img/WTable-action.png)

#### Table actions illustrative example

Let us take the case of an action to delete rows from a table with multiple row selection. You may want to prevent the action if no rows are selected, since that would be a waste of the lengthy page reload; allow the action after confirmation if exactly one row is selected; and prevent the action with an error message if more than a given number of rows are selected (let us assume we will allow a user to delete three rows at a time, but one would be more likely).

Each of these conditions:

* maximum 0 rows with error "please select a row";
* minimum 1 row, maximum 3 rows with warning "are you sure you want to delete these rows";
* minimum four rows with error "you may only delete up to three records at a time".

This combination of action conditions allows for numerous common use-cases such as record comparison (minimum 2), record editing (minimum and maximum both 1), record movement (minimum 1), and record deletion (usually a maximum of 1 but always a minimum of 1).

## UI Properties

The following are the properties of WTable which are available for manipulation within an application and which have a UI or interaction consequence.

### The caption property

The table caption is a string property which represents the title of the table. It is output as the HTML caption Element.

![Table caption](img/WTable-caption.png)

### The striping property

This property, if defined, sets alternating row or column background effects to produce a striped table which may provide usability improvements especially in large tables. Available settings for this property are:

* `ROWS` in which the striping is horizontal.

  ![Table with row striping](img/WTable-stripe-rows.png)

* `COLS` in which the striping is vertical.

  ![Table with column striping](img/WTable-stripe-cols.png)

This property has no default and there is no default striping paradigm. You must explicitly specify striping for any WTable which is to be striped.

### The separators property

This property, if set, will place borders between rows and/or columns to provide visible separation of the set table structure. The available settings for this property are:

* `HORIZONTAL` in which rows are separated by a single pixel combined border.

  ![Table with horizontal separators](img/WTable-separator-horizontal.png)

* `VERTICAL` in which columns are separated by a single pixel combined border.

  ![Table with vertical separators](img/WTable-separator-vertical.png)

* `BOTH` in which both separators are show.

  ![Table with both separators](img/WTable-separator-both.png)

#### Table borders
By default tables have a single pixel border which is shared between the affected cells such that 0.5 pixels is assigned to each cell on each side of the border. This will prevent some user agents from displaying styled borders such as dotted or dashed due to limitations in those user agent's border calculation mechanism.

### The type property

This property determines the model for sub row display. By default all table rows are vertically aligned to the column headers. When this property has the value `HIERARCHIC` then each sub row is indented relative to its parent. This is useful for showing parent-child relationships.

![WTable of type HIERARCHIC](img/WTable-expand-hierarchic.png)

### The hidden property

A WTable may be hidden on page load. When hidden the WTable is not available to any compliant user agent. It is present in the source and is not obscured in any way. This property is determined by a [[WSubordinateControl]]. When a WTable is hidden all of its content is hidden.

## UI Properties of columns

Table columns have properties in addition to those of the parent WTable. The following properties are available for manipulation within an application and which have a UI or interaction consequence.

### The width property

This specifies the preferred width for the column in percent. If you do not specify a width for a column it will be determined by the user agent based on the content of the most content-rich cell in the column.

![Example showing column width](img/WTable-width.png)

### The align property

This specifies the alignment of the content of the column relative to the column. Available settings for this property are:

* `LEFT` (default);
* `CENTER`; and
* `RIGHT`.

The content of a row is always aligned to the top of the row.

![A WTable with column alignment set](img/WTable-align.png)

### The sortable property

This boolean property indicates if a column should be allowed to be sorted by the user is the WTable has sorting enabled. If you specify that a table should be sortable by the user then you must explicitly specify all columns which are to allow sorting. In the illustration below the first two columns are sortable, the third is not.

![A WTable with sortable columns](img/WTable-sort.png)

## UI Properties of rows

Table rows have properties in addition to those of the parent WTable. The following properties are available for manipulation within an application and which have a UI or interaction consequence.

### The unselectable property

This property is available when the WTable has row selection enabled. If set true it will mark the row as not being able to be selected.

![A selectable row compared with an unselectable row](img/WTable-selection-unselectable.png)

### The selected property

If the WTable has row selection enabled and a row is not unselectable then this property will indicate that the row is selected on page load. This does not normally need to be specified explicitly.

![An unselected row compared with a selected row](img/WTable-selection-selected.png)

## Related Components

* [[WDefinitionList]] for laying out name:value pairs;
* [[WFieldLayout]] for laying out input controls;
* [[WPanel]] for generic layout;
* [[WSection]] for generic layout of major UI segments.

## Further information

* [[Applying column filters to WTable|WTable filtering]];
* [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WTable.html);
* [SchemaDoc](https://bordertech.github.io/wcomponents/schema/table_xsd.html);
* [[List of WComponents]].
