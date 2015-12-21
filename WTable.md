WTable is used to create tables. Tables must only be used to layout **tabular data**. It is generally an error to use a table to lay out a navigation system (see [[WMenu]] or [[ListLayout|WPanel ListLayout]]) or form controls (see [[WFieldLayout]]).

## A screenshot of a WTable

* The following screenshot is of a simple WTable:

  ![Screenshot of a simple WTable](img/WTable.png)

* The following screenshot is of a WTable with all available options enabled; this is not necessarily a typical WTable:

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

The content of a table column or row heading is inserted into a HTML th element as described above. The HTML th element specification was changed from HTML4.01 to HTML5 and now allows Flow Content but no `HEADER`, `FOOTER`, `HEADING` content or `SECTIONING` content elements. This change will result in an erroneous error if a WComponents application's transformed output is tested against a validator which uses a HTML4.01 DTD or XHTML1.0 Schema so don't do this!

In addition a row heading **does not** have to be the first child of a tr element. The specification and algorithm for processing rows are both very clear and straight-forward on this point.

### Hiding column headings

A column heading may be hidden on page load. This is done by specifying the WTable's header's hidden property to be `true`. If set `true` the column headings will be moved out of the viewport but will still be available to assistive technologies. This is **strongly discouraged** since your table should **always** provide **all** users with information as to the data presented. _This property is under review and may be removed in future releases_.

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

If the WTable is in the `disabled` state then all row selection is disabled.

#### Single selection

When single selection is specified selecting a row will automatically deselect the previously selected row (if any). The rows are analogous to a set of radio buttons and may be navigated using the arrow keys. The row selection indicator is a decoration which appears similar to a radio button and the selected state of the row is indicated in a manner equivalent to the appearance of a selected radio button.

![Table with single row selection](img/WTable-selection-single.png)

#### Multiple selection

When multiple selection is specified selecting a row will not automatically deselect the previously selected row(s). The rows are analogous to a set of check boxes. The row selection indicator is a decoration which appears similar to a check box and the selected state of the row is indicated in a manner equivalent to the appearance of a selected check box. Unlike a set of check boxes though selectable rows may be navigated by the keyboard using the arrow keys.

![Table with multiple row selection](img/WTable-selection-multi.png)

#### Select all/none controls

If multiple selection is enabled and the current table view (for example if pagination is enabled) contains at least one selectable row then the table may be given a set of controls to allow the user to select or deselect all visible rows. This control is analogous to [[WSelectToggle]] and is able to appear in the same forms:

* TEXT which consists of two controls, one to select all and one to deselect all rows. This control is placed in the table header above the column headers and aligned to the left of the table.
  ![Table with multiple row selection and select all as text](img/WTable-selection-multi-text.png)

* CONTROL which consists of a single tri-state check box analog which toggles through the selected states and the state of which indicates whether all, some or none of the rows are selected. This control is placed in the table header along-side the column headers in the column header for the selection indicator.

  ![Table with multiple row selection and select all as control](img/WTable-selection-multi-control.png)

#### Reflecting the state of row selection

Only perceptible rows are able to have their state changed by the select all/none controls.

If the table has collapsed sub rows or pagination then using select all (for example) will only select those rows visible to the user and the control may be in the "mixed" state. Whilst there are means to overcome this limitation we do not generally allow a user to interact with controls they are not able to perceive as this is somewhat akin to magic.

#### Select all/none acts only on rows
The select all/none control(s) will only act on selectable rows. If the table contains WCheckBox components their state is unaffected by these controls. A WSelectToggle can adjust the state of WCheckBox components within a WTable and any multi-selectable table rows within its target container.

### Row expansion

WTable supports multiple levels of sub row.

![Table with sub rows](img/WTable-expand.png)

The appearance of the sub row content relative to its parent row is determined by the WTable's `type` property where the `HIERARCHIC` type will cause a sub row to be indented.

![Table with indented sub rows](img/WTable-expand-hierarchic.png)

A table row with a sub row is expanded or collapsed by interacting with the sub row collapse control button.

#### Modes for row expansion

Table row expansion supports the following modes:

* CLIENT in which the sub row exists in the original page payload and expansion merely shows it, this should be the mode in most cases;
* LAZY in which the sub row content is fetched only when the row is expanded, if the row is expanded on page load this is the same as CLIENT, this mode will replace the whole table and should only be used if the rows are very unlikely to be expanded;
* DYNAMIC in which the sub row content is fetched each time the row is expanded.

#### Client mode incompatibility with pagination

Row expansion mode client is incompatible with pagination mode client. If your table has both row expansion and pagination then one of these must be mode DYNAMIC.
For more information about Modes, performance implications, and determining the correct mode to specify see [[Ajax modes]].

#### Expand/Collapse all controls

A table with row expansion enabled and with at least one expandable row in the current view may be specified to have a set of expand all/collapse all buttons which are analogous to [[WCollapsibleToggle]].This control is placed in the table header above the column headers and aligned to the right of the table.

![A table's expand all/none controls](img/WTable-expand-all.png)

### Table pagination

Pagination allows a large table to be split into sections for easier consumption and improved client performance. It is most appropriate for large data sets such as tabular data returned from search results (imagine getting a table of data after searching for name "Smith"). When specifying table pagination you must specify the appropriate number of rows to return per page. All other aspects of pagination are determined by the results set.

![WTable with pagination](img/WTable-page.png)

If a table has pagination enabled then the table will show pagination controls. These controls are placed in the table footer and aligned to the right of the table. The user may change page by interacting with either of the drop down page list or the pagination buttons.

#### Modes for pagination

Table pagination supports the following modes:

* CLIENT in which the all pages exist in the original page payload and pagination merely changes which page is shown;
* DYNAMIC in which the page is changed using AJAX.

#### Client mode incompatibility with row expansion
Pagination mode client is incompatible with row expansion mode client. If your table has both row expansion and pagination then one of these must be mode DYNAMIC.
For more information about Modes, performance implications, and determining the correct mode to specify see Modes and Performance.

#### User selectable rows per page

If a WTable has pagination enabled then it can be configured to allow the user to opt to show a different number of rows per page than the default number. This is done via a dropdown in the pagination controls. The values the user can select are determined by the individual application.

![Table with selectable rows per page](img/WTable-page-rpp.png)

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

Table sorting supportsonly mode DYNAMIC in which the data order is changed using AJAX.

### Table actions

A table action is a [[submit button|WButton]] and performs a complete form submission. Unlike a normal [[WButton]], however, a table action may be tied to the state of selected rows in a particular table. The table action can also include a custom message as either a warning (which allows the user to continue the action after confirmation) or an error (which prevents the action) based on a minimum and/or maximum number of rows selected.

A particular action may include a warning under some conditions and an error under others. A table action need not be tied to any row selection condition(s) and table actions are available even if the table does not support row selection. If the table does not support row selection then no conditions should be specified for an action since they will not be able to be met.

When a WTable has actions they are invoked from buttons placed in a row in the table footer and aligned to the left of the table.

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

* ROWS in which the striping is horizontal.

  ![Table with row striping](img/WTable-stripe-rows.png)

* COLS in which the striping is vertical.

  ![Table with column striping](img/WTable-stripe-cols.png)

This property has no default and there is no default striping paradigm. You must explicitly specify striping for any WTable which is to be striped.

### The separators property

This property, if set, will place borders between rows and/or columns to provide visible separation of the set table structure. The available settings for this property are:

* HORIZONTAL in which rows are separated by a single pixel combined border.

  ![Table with horizontal separators](img/WTable-separator-horizontal.png)

* VERTICAL in which columns are separated by a single pixel combined border.

  ![Table with vertical separators](img/WTable-separator-vertical.png)

* BOTH in which both separators are show.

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

* LEFT (default);
* CENTER; and
* RIGHT.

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
