WTree is a selection component with the appearance of a branching tree. It is a common UI construct which is often mis-applied to navigation in web systems. The closest analog to WTree with which many people may be familiar is the tree structure found in a file manager such as windows explorer or OX X finder app. The tree in these applications is used to select a file or directory, the act of selection then determines what happens with the selected item. It is _not_ incorrect to use a tree as a navigation tool so long as the state of the tree reflects the selected node: navigation is a consequence of selection.

## Why is WTree a selection tool?

A tree is a selection tool because that is what it is. In common web use a tree may be used as a navigation tool, but this is a side effect. WTree is exposed as a compound widget with a [WAI-ARIA role of `tree`](http://www.w3.org/TR/2011/CR-wai-aria-20110118/roles#tree). This role is a subclass of the [`select` role](http://www.w3.org/TR/2011/CR-wai-aria-20110118/roles#select) which is:

> A form widget that allows the user to make selections from a set of choices.
> http://www.w3.org/TR/2011/CR-wai-aria-20110118/roles#select

Each item in a WTree is exposed with the [WAI-ARIA `treeitem` role](http://www.w3.org/TR/wai-aria/roles#treeitem).

## HTML output

WTree will output a HTML div element. This precludes a WTree from being placed in the content of WComponents which must [[only contain phrasing content|WComponent content models]]. The tree will also contain button elements so must not be placed in any context which precludes [[interactive elements|WComponent content models]].

## Access without a mouse

All of the interactions of a tree are able to be driven from a keyboard or other device. The interactions are based on the WAI-ARIA Authoring Practices produced by the [World Wide Web Consortium](http://www.w3.org/):

* [WAI-ARIA authoring practices for a WTree](http://www.w3.org/TR/wai-aria-practices/#TreeView)

For keyboard users a WMenu provides a single focus point and focus within the menu is generally driven from the ARROW keys. In all cases pressing `TAB` will exit the menu.

## UI Properties

The following properties of WTree impact how the tree appears and functions in the UI.

## The Type property
This property determines whether the tree is a vertical tree view (default) or a horizontal tree. This property has a significant effect on how the component renders and how it is used. The available values for this property are:

* Type.VERTICAL will create a vertical tree; and
* Type.HORIZONTAL will create a horizontal tree.

### The selectMode property

This property indicates the item selection model for all of the tree's items **including branching items**. A WTree **must** have a selection mode. The default is SINGLE which allows only one item to be selected at a time. In this state a tree is a complex analog of a [[group of radio buttons|WRadioButtonSelect]]. The options for this property are:

* SelectMode.SINGLE; and
* SelectMode.MULTIPLE.

When in multiple selection mode the WTree is a complex and hard-to-use analog of a [[group of related check boxes|WCheckBoxSelect]].

### The disabled property

A WTree may be disabled on page load. When disabled the WTree will not respond to user input or interaction. All items will be disabled and will not be able to be selected or deselected. Branching items will not be able to be expanded or collapsed.

If the WTree is _not_ disabled individual items may be disabled to prevent the selected or expanded state from being changed.

This property may be used in conjunction with [[WSubordinateControl]] controls to enable or disable the tree without making another server call. It is currently not possible to use a simple [[WSubordinateControl]] to change the disabled state of individual items in the tree.

### The hidden property

A WTree may be hidden on page load. When hidden the WTree is not available to any compliant user agent. It is present in the source and is not obscured in any way. This property is determined by a [[WSubordinateControl]].

### The expansion mode property

This property determines how the content of branches is loaded. It has the following options:

* ExpandMode.CLIENT (default). All treeitems are sent in a single view and are immediately available when a branch is expanded. This is the most appropriate mode for small trees which are likely to be expanded.
* ExpandMode.LAZY. In this mode the items which are in any closed branch are acquired as and when the branch is expanded. Once loaded they persist for the life of the tree (usually until the view is replaced or refreshed). This is an appropriate mode for trees with large numbers of items in branches or trees with branches which are less likely to be expanded, but only when the content of a branch is not time-dependent or likely to change within the life of a given view.
* ExpandMode.DYNAMIC. In tis mode tree items are obtained when a branch is opened as per ExpandMode.LAZY. If the branch is subsequently closed and re-opened the items are fetched again. This mode is most appropriate for trees in which the data bound to items in branches is likely to change regularly or is time dependent. This mode may cause a lot of traffic between the client and the application server if the tree is heavily used.

## Sending state to the application

WTree will, if not disabled, send the following state items to the application during a POST (through AJAX or a https form POST):

* the row identifier of each selected item;
* the row identifier of each expanded item.

If the expansion `mode` is either `LAZY` or `DYNAMIC` then each request for new items will _only_ report the row identifier of the item currently being expanded.

## AJAX and WTree

WTree may be a trigger for a [[WAjaxControl]]. In this case the full state of the tree is reported along with the state of the rest of the current view and may be used to update other sections of the UI. The AJAX action will be undertaken on selection and deselection of items, _not_ on expand/collapse.

Triggering a [[WAjaxControl]] is not undertaken on expand/collapse as branch expansion should not be tied to any extraneous event: when a user expands a tree branch she expects the action to be expanding the branch and __not__ changing random other stuff in the UI. Note, however, that if the `type` is `Type.HORIZONTAL` then expansion is _always_ linked to selection and the only way to collapse a branch is to select an item which is neither in the branch nor is the branch's parent item, and therefore collapsing a branch is _always_ associated with selection, though not the selection of the branch's parent item. Clear as mud.

## Related Components

* [[WComponent form controls]]
* [[WMenu Type.TREE|WMenu]] (deprecated)

### Alternative multi selection components

* [[WCheckBoxSelect]]
* [[WMultiDropdown]]
* [[WMultiSelect|WSingleSelect]]
* [[WMultiSelectPair]]

### Alternative single selection components

* [[WDropdown]]
* [[WRadioButton]]
* [[WRadioButtonSelect]]
* [[WSingleSelect]]

## Further information

* [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WTree.html);
* [SchemaDoc](https://bordertech.github.io/wcomponents/schema/tree_xsd.html);
* [SchemaDoc treeItem](https://bordertech.github.io/wcomponents/schema/treeItem_xsd.html);
* [WAI-ARIA tree role](http://www.w3.org/TR/wai-aria/roles#tree);
* [WAI-ARIA treeitem role](http://www.w3.org/TR/wai-aria/roles#treeitem);
* [WAI-ARIA authoring practices for a tree](http://www.w3.org/TR/wai-aria-practices/#TreeView);
* [[List of WComponents]].
