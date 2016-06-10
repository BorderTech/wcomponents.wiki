WMenu is a component for creating menus. It has a number of styled outputs determined by the `type` property.

## HTML output

WMenu will output a HTML menu Element. This precludes a WMenu from being placed in the content of WComponents which must [[only contain phrasing content|WComponent content models]].

WMenus must not be nested.

## Usability and accessibility issues with WMenu

It is possible to create a WCAG 2.0 level AA compliant menu using WMenu. This does require that the individual items are created in an accessible way: if a WMenuItem or WSubMenu has text content then accessibility is guaranteed, otherwise the components used as the content of the [[WMenuItem]] or [[WSubMenu]] must be individually accessible.

### Access without a mouse

All of the interactions of a menu are able to be driven from a keyboard or other device. There are variations in the interaction models between a WMenu of type `TREE` and those of other types. The interactions are based on the WAI-ARIA Authoring Practices produced by the [World Wide Web Consortium](http://www.w3.org/):

* [WAI-ARIA authoring practices for a menu of type type BAR, FLYOUT or COLUMN](http://www.w3.org/TR/wai-aria-practices/#menu)
* [WAI-ARIA authoring practices for a menu of type TREE](http://www.w3.org/TR/wai-aria-practices/#TreeView)

For keyboard users a WMenu provides a single focus point and focus within the menu is generally driven from the ARROW keys. In all cases pressing `TAB` will exit the menu.

### Menus or Buttons?

A simple one level bar menu could easily be a row of [[WButton]] components. Using a menu provides to following advantages:

* menus have a single focus point which makes it quicker to by-pass when using a keyboard;
* [[WMenuItem]] and [[WSubMenu]] allow selection which provides 'stickiness'; so the state of a menu item can be remembered between page loads;
* sets of similar functions may be placed into a [[WSubMenu]] reducing the visual clutter of a large set of buttons.

On the other hand you may prefer to use a row of WButton components if:

* your control set is only two or three commands and one of them is a submit/save command;
* the commands are to be placed in a non-contiguous block;
* your design requires the controls take on a simple link-like appearance;
* you _really_ like buttons.

## WMenu content

A WMenu may contain any combination of the following WComponents in any order:

* [[WMenuItem]]
* [[WSubMenu]]
* [[WSeparator]]

## UI Properties

The following are the properties of WMenu which are available for manipulation within an application and which have a UI or interaction consequence.

### The type property

This property determines the appearance and interaction model of a WMenu. Available settings for this property are

* `BAR`;
* `FLYOUT`;
* `TREE` (deprecated in favour of [[WTree]]); and
* `COLUMN`.

#### Type BAR

Type `BAR` outputs a horizontal menu bar which is intended to emulate a typical desktop application menu bar. A menu of type `BAR` will appear to fill the horizontal space available to it. Each [[WMenuItem]] and/or [[WSubMenu]] added directly to the WMenu will appear as an interactive control and will occupy only the amount of space required to display its labeling element's content. There may be a section of inactive menu bar after the last [[WMenuItem]] or [[WSubMenu]] has been rendered. A WMenu of type `BAR` will be the height of the largest label of any [[WMenuItem]] or [[WSubMenu]] added directly to it.

A WMenu of type `BAR` may only have one [[WSubMenu]] open at any given level. No [[WSubMenu]] will be open on page load.

#### Type FLYOUT

Type `FLYOUT` outputs a horizontal menu bar which will fill only enough horizontal space to output the label components of the [[WMenuItem]] and [[WSubMenu]] components added directly to it. Each [[WMenuItem]] and/or [[WSubMenu]] added directly to the WMenu will appear as an interactive control and will occupy only the amount of space required to display its labeling element's content. A WMenu of type `FLYOUT` will be the height of the largest label of any [[WMenuItem]] or [[WSubMenu]] added directly to it. The labeling element's content may wrap. If this is unwanted you must specify that any soft wrap point (such as white space) be adjusted to attempt to prevent wrapping. You should not that only single white space characters can be changed to a character entity which can be guaranteed to not cause a soft wrap point in all user agents.

A WMenu of type `FLYOUT` may only have one [[WSubMenu]] open at any given level. No [[WSubMenu]] will be open on page load.

#### Type TREE

Type.TREE is being phased out in favour of [[WTree]]<a href="#user-content-n1" name="a1"><sup>1</sup></a>.

A menu of type `TREE` displays as a vertical menu. Each [[WSubMenu]] added to the menu is indented relative to its parent. Each [[WMenuItem]] and [[WSubMenu]] opener control occupies the full width available to the menu.

A WMenu of type `TREE` may have any number of [[WSubMenu]]s open at any time though a nested [[WSubMenu]] may only be open if its parent [[WSubMenu]] is open. In this type of menu one or more [[WSubMenu]] may be open on page load.

#### Type COLUMN

WMenu of type `COLUMN` is rendered as a single column of menu options. The menu will fill the available horizontal space so should generally be placed into a layout component such as a [[WColumn]] or a [[WPanel]] with a [[ColumnLayout|WPanel ColumnLayout]].

If a WMenu of type `COLUMN` has sub menus then each [[WSubMenu]] will open to the side of the column positioned beside its opener button. This is similar to nested [[WSubMenu]]s of types `BAR` and `FLYOUT`. Each sub menu is transient and will flow over other content. If a submenu overflows the right edge of the viewport then it will attempt to open to the left instead of to the right. A WMenu of type `COLUMN` may only have one [[WSubMenu]] open at any given level. No [[WSubMenu]] will be open on page load.

### The selectMode property

Menus allow selection of [[WMenuItem]]s. This property, if specified, indicates the menu item selection model for [[WMenuItem]]s which are added directly to the WMenu. [[WMenuItem]]s added to [[WSubMenu]]s take their selection model from the [[WSubMenu]] selectMode property if it is set, otherwise from this property.

If the WMenu type is `TREE` then the entire menu has a single menu item selection model and it is determined by this property. The [WAI-ARIA authoring practices](http://www.w3.org/TR/wai-aria-practices/#TreeView) for a tree preclude changing the selection mode at the WSubMenu level due to the nature of the [WAI-ARIA role](http://www.w3.org/TR/wai-aria/roles#treeitem) applied to items in the tree.

### The disabled property

A WMenu may be disabled on page load. When disabled the WMenu will not respond to user input or interaction. All [[WMenuItem]] and [[WSubMenu]] components in the menu will also be disabled. Individual [[WSubMenu]] and [[WMenuItem]] components support the disabled state for finer grained control over what menu items need to be disabled for any particular use case.

This property may be used in conjunction with [[WSubordinateControl]] controls to enable or disable content without making another server call.

### The hidden property

A WMenu may be hidden on page load. When hidden the WMenu is not available to any compliant user agent. It is present in the source and is not obscured in any way. This property is determined by a [[WSubordinateControl]]. When a WMenu is hidden all of its content is hidden.

## Style quirks and undocumented magic

If a WMenu of type BAR is the first component added to a [[WSection]] or a [[WPanel]] of type `CHROME` or `ACTION` then the menu will 'dock' to the title bar and will not be indented as per the rest of the panel's content.

If a WMenu of Type BAR is in a [[WPanel]] of Type `HEADER` _and_ the WMenu has more than one child (either [[WMenuItem]] or [[WSubMenu]]) it will collapse to a single item associated with a (theme-dependent) "hamburger" icon.

## Related Components
* [[WButton]]
* [[WMenuItem]]
* [[WSubMenu]]
* [[WTree]] replaces WMenu Type.TREE from WComponents 1.1.0.

## Further information

* [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WMenu.html);
* [SchemaDoc](https://bordertech.github.io/wcomponents/schema/menu_xsd.html);
* [WAI-ARIA menu role](http://www.w3.org/TR/wai-aria/roles#menu);
* [WAI-ARIA menubar role](http://www.w3.org/TR/wai-aria/roles#menubar);
* [WAI-ARIA tree role](http://www.w3.org/TR/wai-aria/roles#tree);
* [WAI-ARIA menuitem role](http://www.w3.org/TR/wai-aria/roles#menuitem);
* [WAI-ARIA menu menuitemcheckbox](http://www.w3.org/TR/wai-aria/roles#menuitemcheckbox);
* [WAI-ARIA menu menuitemradio](http://www.w3.org/TR/wai-aria/roles#menuitemradio);
* [WAI-ARIA treeitem role](http://www.w3.org/TR/wai-aria/roles#treeitem);
* [WAI-ARIA authoring practices for a menu](http://www.w3.org/TR/wai-aria-practices/#menu);
* [WAI-ARIA authoring practices for a tree](http://www.w3.org/TR/wai-aria-practices/#TreeView);
* [[List of WComponents]].

## Notes
1. <a name="n1">Type.TREE</a> may be replaced with a purely navigational tree-like structure which does not have the selection and interaction limitations of the [WAI-ARIA role of `tree`](http://www.w3.org/TR/2011/CR-wai-aria-20110118/roles#tree) and its associated [authoring practices](http://www.w3.org/TR/wai-aria-practices/#TreeView) if there is sufficient demand **and** it is possible to create an accessible and usable branching structure which is not a [tree](http://www.w3.org/TR/2011/CR-wai-aria-20110118/roles#tree). <a href="#user-content-a1">Back to Type.TREE properties</a>.
