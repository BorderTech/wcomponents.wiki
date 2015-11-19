WSubMenu is a component for adding a sub menu to a menu. The appearance and interaction model of a sub menu is determined by the [[WMenu]] `type` property. WSubMenus may be nested inside other WSubMenus.

A sub menu for a [[WMenu]] of type `BAR` or `FLYOUT` opens downwards if it is added directly the the [[WMenu]] or sideways (to the right unless it hits the right edge of the viewport) if it is added to another WSubMenu. A sub menu for a [[WMenu]] of type `TREE` opens downwards and the sub menu content is indented relative to the sub menu opening control. A sub menu for a [[WMenu]] of type `COLUMN` opens to the right of the previous [[WMenu]] or WSubMenu and is positioned relative to the opener button.

## Restrictions on the WSubMenu label content

WSubMenu uses [[WDecoratedLabel]] as its labeling component and this is used to provide the content of the sub menu opening control. This opening control is a HTML button element and the outputs an interactive control and its labeling component must comply with:

* the content must include palpable content
* the content must include content which is available to assistive technologies, for example if the WSubMenu's WDecoratedLabel contains only an image then that image must have an appropriate 'alt' attribute which indicates the intent and purpose of the menu item;
* the content must contain only phrasing content which precludes all WComponents which output non-phrasing content;
* the content may not contain any interactive content (see WComponents which output interactive content) or labels.

## WSubMenu content

A WSubMenu may contain any combination of the following WComponents in any order:

* [[WMenuItem]]
* [[WMenuItemGroup]]
* [[WSeparator]]
* [[WSubMenu]]


## UI Properties

The following are the properties of WSubMenu which are available for manipulation within an application and which have a UI or interaction consequence.

### The open property

This indicates that the sub menu should be open, with visible content, on page load. This property has no effect unless the [[WMenu]] type is `TREE`.

### The selectMode property

Menus allow selection of [[WMenuItem]]s. This property, if specified, indicates the menu item selection model for WMenuItems which are added to this sub menu. If this property is not set then WMenuItems added to the sub menu take their selection model from the [[WMenu]] selectMode property if it is set.

This property is ignored if the [[WMenu]] type is `TREE` in which case the entire menu has a single menu item selection model and it is determined by the [[WMenu]] selectMode. The [WAI-ARIA authoring practices for a tree](http://www.w3.org/TR/wai-aria-practices/#TreeView) preclude changing the selection mode at the WSubMenu level due to the nature of the [WAI-ARIA role applied to items in the tree](http://www.w3.org/TR/wai-aria/roles#treeitem).

### The selectable property

This property has three states: `true`, `false` and not set. If `true` then the sub menu will be able to be selected; if false the sub menu will not be able to be selected; if not set the sub menu will be able to be selected if the nearest ancestor WSubMenu or [[WMenu]] has a `selectMode` property set to allow selection.

If you have a [[WMenu]] or WSubMenu which supports selection of then you must specify which (if any) WSubMenus in that sub-menu or menu are not selectable; otherwise all WSubMenus in that sub-menu or menu will be selectable.

Conversely, if you have a WSubMenu or [[WMenu]] which does not support selection you must specify explicitly any WSubMenu which is able to support being selected; otherwise no WSubMenus will be able to be selected.

### The selected property

For the purposes of UI specification this Boolean property indicates whether a sub menu is selected by default. It is not normally set as the selection will be determined by user interaction. This property is ignored if the sub menu is deemed to not be selectable.

### The mode property

This property determines the loading paradigm for the WSubMenu's content. The following Modes are supported:

* CLIENT in which the content is always present on page load and opening the sub menu does not involve any interaction with the server.
* SERVER in which the content is present only if the sub menu is open. Opening a SERVER mode sub menu will cause a form submission and reload of the entire page. You should never specify this mode unless the WSubMenu's nearest [[WMenu]] ancestor is of type `TREE`.
* LAZY in which the content is only present if the sub menu is open. The content will be fetched using AJAX if and when the sub menu is first opened. Once the sub menu has been opened the content is kept for the life of the page.
* DYNAMIC in which the content is only present if the sub menu is open. The content will be fetched using AJAX if and each time the sub menu is opened.
* EAGER in which the content is not present on page load. The content will be fetched using AJAX as the page loads and in a separate request. It is loaded into the sub menu as soon as it is available. Once the content is loaded it is kept for the life of the page.
For more information about Modes, performance implications, and determining the correct mode to specify see [[Ajax modes]].

### The disabled property

A WSubMenu may be disabled on page load. When disabled the WSubMenu will not respond to user input or interaction. A WSubMenu will also be disabled if any ancestor WSubMenu or the [[WMenu]] is disabled. A disabled sub menu will not be able to be opened or closed, if it is open on page load it will remain open. Sub menus of a [[WMenu]] of type `BAR` or `FLYOUT` are not able to be opened.

### The hidden property

A WSubMenu may be hidden on page load. When hidden the WSubMenu is not available to any compliant user agent. It is present in the source and is not obscured in any way. This property is determined by a [[WSubordinateControl]]. When a WSubMenu is hidden its labelling component and content are also hidden.

#### Hidden is not closed
When a WSubMenu is closed its content is 'hidden' but its label, which is used to toggle the open state, is available. When a WSubMenu is hidden both the label and content are hidden and the open state is irrelevant and not able to be toggled.

## Access Keys

A WSubMenu may be given an access key to provide rapid keyboard access. This will only be available is the WSubMenu is added directly to a [[WMenu]]. For WSubMenus which are inside another WSubMenu the WAI-ARIA recommendation for keyboard interaction for a menu or tree view which stipulates that pressing a letter key will focus the next visible node the label of which begins with the letter pressed.

## Adding non-text content to a WSubMenu opener

### Adding an icon to a WSubMenu

WSubMenu contains a [[WDecoratedLabel]] and therefore a [[WImage]] may be added to any part of the WSubMenu opener.

To maximise the user's comfort in using a WSubMenu with an image the following are recommended:

* If the [[WMenu]] Type is `BAR` or `FLYOUT`:
  * If the WSubMenu is at the top level of the [[WMenu]] then either:
    * all WSubMenu openers and WMenuItems should consist of only an iconic WImage which should be added to the WDecoratedLabel body segment; or
    * all WSubMenu openers and WMenuItems should consist of a text explanation which should be added to the WDecoratedLabel body segment and an optional iconic WImage which should be added to the WDecoratedLabel head segment.
  * If the WSubMenu is inside another WSubMenu then all WSubMenu openers and WMenuItems should consist of a text explanation which should be added to the WDecoratedLabel body segment and an optional iconic WImage which should be added to the WDecoratedLabel head segment.
* If the [[WMenu]] type is `TREE` then all WSubMenu openers and WMenuItems should consist of a text explanation which should be added to the WDecoratedLabel body segment and an optional iconic WImage which should be added to the WDecoratedLabel head segment. Note, however, it is not considered an error to add all iconic WImages to the WDecoratedLabel tail segment in a tree though this is unconventional.
* If the [[WMenu]] type is `COLUMN` then all WSubMenu openers and WMenuItems should consist of a text explanation which should be added to the WDecoratedLabel body segment and an optional iconic WImage which should be added to the WDecoratedLabel head segment.
Adding other content to the WSubMenu

In general it is poor practice to add any content other than a single image and a single piece of text to a WSubMenu's [[WDecoratedLabel]]. In particular nothing should be added to the [[WDecoratedLabel]] tail component for any WSubMenu unless that WSubMenu is in a [[WMenu]] of type `TREE`. In all other cases the tail component may become reserved for displaying the sub-menu opener indicator.

## Related Components

* [[WMenu]]
* [[WMenuItem]]

## Further information

* [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WSubMenu.html);
* [SchemaDoc](https://bordertech.github.io/wcomponents/schema/submenu_xsd.html);
* [[List of WComponents]].
