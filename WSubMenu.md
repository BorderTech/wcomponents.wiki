WSubMenu is a component for adding a sub menu to a [[WMenu]]. The appearance and interaction model of a sub menu is determined by the [[WMenu]]'s' `MenuType` property. WSubMenus may be nested inside other WSubMenus.

## Contents

<!-- TOC depthFrom:2 depthTo:4 withLinks:1 updateOnSave:0 orderedList:0 -->

- [Contents](#contents)
- [Why use WSubMenu](#why-use-wsubmenu)
	- [When not to use](#when-not-to-use)
- [Sample appearance](#sample-appearance)
	- [MenuType.BAR](#menutypebar)
	- [MenuType.COLUMN](#menutypecolumn)
	- [MenuType.FLYOUT](#menutypeflyout)
	- [MenuType.TREE](#menutypetree)
- [Accessibility](#accessibility)
	- [Label content](#label-content)
	- [Access Keys](#access-keys)
- [Responsive design](#responsive-design)
- [UI Properties](#ui-properties)
	- [The open property](#the-open-property)
	- [The selectMode property](#the-selectmode-property)
	- [The mode property](#the-mode-property)
	- [The disabled property](#the-disabled-property)
	- [The hidden property](#the-hidden-property)
		- [Hidden is not closed](#hidden-is-not-closed)
- [Adding non-text content to a WSubMenu opener](#adding-non-text-content-to-a-wsubmenu-opener)
	- [Adding an icon to a WSubMenu](#adding-an-icon-to-a-wsubmenu)
	- [Adding other content to the WSubMenu](#adding-other-content-to-the-wsubmenu)
- [Related components](#related-components)
- [Further information](#further-information)

<!-- /TOC -->

## Why use WSubMenu

WSubMenu should be used to group a set of menu options which are adequately described by a single short descriptive label.

Some examples of appropriate use of WSubMenu include:

  - as the _only_ child of a [[WMenu of` MenuType.FLYOUT`|WMenu#menutype-flyout]] to make a menu which occupies a single icon's worth of space;
  - as _every_ child of a [[WMenu of `MenuType.BAR`|WMenu#menutype-bar]] to make a menu bar as commonly found in desktop applications.

### When not to use

It is recommended that WSubMenu ought _not_ be nested and _should not_ be nested more than one level (that it, a WSubMenu should not be added to a WSubMenu which is already the child of a WSubMenu - clear as mud).

For most web applications, and especially applications which are likely to be used on the Internet rather than on an intranet, that WSubMenu be avoided if possible and should **never** be nested in another WSubMenu.

## Sample appearance

A sub menu for a [[WMenu]] of [[`MenuType.BAR`|WMenu#menutype-bar]] or [[`MenuType.FLYOUT`|WMenu#menutype-flyout]] opens downwards if it is added directly to the [[WMenu]] or sideways (to the right unless it hits the right edge of the viewport) if it is added to another WSubMenu. A sub menu for a [[WMenu]] of [[`MenuType.TREE`|WMenu#menutype-tree]] opens downwards and the sub menu content is indented relative to the sub menu opening control. A sub menu for a [[WMenu]] of [[`MenuType.COLUMN`|WMenu#menutype-column]] opens to the right of the previous [[WMenu]] or WSubMenu and is positioned relative to the opener button.

### MenuType.BAR

![A WSubMenu in a WMenu of MenuType.BAR](img/WMenu-bar-open.png)

### MenuType.COLUMN

![A WSubMenu in a WMenu of MenuType.COLUMN](img/WMenu-column-open.png)

### MenuType.FLYOUT

![A WSubMenu in a WMenu of MenuType.FLYOUT](img/WMenu-flyout-open.png)

### MenuType.TREE

![A WSubMenu in a WMenu of MenuType.TREE](img/WMenu-tree-open.png)

## Accessibility

WSubMenu may be accessed and opened from the keyboard. It implements the key navigation suggested by the [WAI-ARIA authoring practices for a menu](https://www.w3.org/TR/wai-aria-practices/#menu). The accessibility of a WSubMenu is dependent on the quality of its label content.

### Label content

WSubMenu uses [[WDecoratedLabel]] as its labeling component and this is used to provide the content of the sub-menu opening control. This opening control is a [HTML button element](https://html.spec.whatwg.org/multipage/forms.html#the-button-element) and its labeling component must comply with:

  - the content must include palpable content
  - the content must include content which is available to assistive technologies, for example if the WSubMenu's [[WDecoratedLabel]] contains only an [[image|WImage]] then that image must have an appropriate 'alt' attribute which indicates the intent and purpose of the sub menu;
  - the content must contain only phrasing content which precludes all [[WComponents which output non-phrasing content|WComponent content models#flow-content-which-is-not-phrasing-content]];
  - the content may not contain any [[interactive content|WComponent content models#interactive-components]] or [[labels|WLabel]].

It is strongly recommended that the content consist of plain text (with optional icon) _or_ an icon if the [[WDecoratedLabel]] has as adequate toolTip.

### Access Keys

A WSubMenu may be given an access key to provide rapid keyboard access. This will only be available is the WSubMenu is added directly to a [[WMenu]]. For WSubMenus which are inside another WSubMenu the [WAI-ARIA recommendation for keyboard interaction for a menu](https://www.w3.org/TR/wai-aria-practices/#menu) which stipulates that pressing a letter key will focus the next visible node the label of which begins with the letter pressed.

## Responsive design

The default WComponents theme has a set of simple responsive design styles which can be applied to WSubMenu (except when the ancestor [[WMenu]] is of [[MenuType.TREE|WMenu#menutype-tree]]). The in-built responsive design aspects of WSubMenu are:

  - triggered at small screen width as commonly found on phone-like devices;
  - all WSubMenus open full-screen with larger text items which are easier to hit;
  - open WSubMenus show a close option which contains the text content of the [[WSubMenu opener|WDecoratedLabel]].

See [[Responsive Design]] for more information about responsive design built in to WComponents.

## UI Properties

The following are the properties of WSubMenu which are available for manipulation within an application and which have a UI or interaction consequence.

### The open property

This indicates that the sub menu should be open, with visible content, on page load. This property **has no effect** unless the [[WMenu]] has [[`MenuType.TREE`|WMenu#menutype-tree]].

![Open tree menu](img/WMenu-tree-open.png)

### The selectMode property

Menus allow selection of [[WMenuItem]]s. This property, if specified, indicates the menu item selection model for WMenuItems which are added to this sub menu. If this property is not set then WMenuItems added to the sub menu take their selection model from the [[WMenu]] selectMode property if it is set.

### The mode property

This property determines the loading paradigm for the WSubMenu's content. For more information about Modes, performance implications, and determining the correct mode to specify see [[Ajax modes]].

### The disabled property

A WSubMenu may be disabled on page load. When disabled the WSubMenu will not respond to user input or interaction. A WSubMenu will also be disabled if any ancestor WSubMenu or the [[WMenu]] is disabled. A disabled sub menu will not be able to be opened or closed, if it is open on page load it will remain open. Sub menus of a [[WMenu]] of MenuType `BAR` or `FLYOUT` are not able to be opened.

### The hidden property

A WSubMenu may be hidden on page load. When hidden the WSubMenu is not available to any compliant user agent. It is present in the source and is not obscured in any way. This property is determined by a [[WSubordinateControl]]. When a WSubMenu is hidden its labelling component and content are also hidden.

#### Hidden is not closed

When a WSubMenu is closed its content is 'hidden' but its [[label|WDecoratedLabel]], which is used to toggle the open state, is available. When a WSubMenu is hidden both the [[label|WDecoratedLabel]] and content are hidden and the open state is irrelevant and not able to be toggled.

## Adding non-text content to a WSubMenu opener

### Adding an icon to a WSubMenu

WSubMenu contains a [[WDecoratedLabel]] and therefore a [[WImage]] may be added to any part of the WSubMenu opener.

To maximise the user's comfort in using a WSubMenu with an image the following are recommended:

  - If the [[WMenu]] MenuType is [[`BAR`|WMenu#menutype-bar]] or `FLYOUT`:
    - If the WSubMenu is at the top level of the [[WMenu]] then either:
      - all WSubMenu openers and [[WMenuItem]]s should consist of only an iconic [[WImage]] (or theme icon) which should be added to the [[WDecoratedLabel]] `body` segment; or
      - all WSubMenu openers and [[WMenuItem]]s should consist of a text explanation which should be added to the [[WDecoratedLabel]] `body` segment and an optional iconic [[WImage]] (or theme icon) which should be added to the [[WDecoratedLabel]] `head` segment.
    - If the WSubMenu is inside another WSubMenu then all WSubMenu openers and [[WMenuItem]]s should consist of a text explanation which should be added to the [[WDecoratedLabel]] `body` segment and an optional iconic [[WImage]] which should be added to the [[WDecoratedLabel]] `head` segment.
  - If the [[WMenu]] type is `TREE` then all WSubMenu openers and [[WMenuItem]]s should consist of a text explanation which should be added to the [[WDecoratedLabel]] `body` segment and an optional iconic [[WImage]] (or theme icon) which should be added to the [[WDecoratedLabel]] `head` segment. Note, however, it is not considered an error to add all iconic [[WImage]]s to the [[WDecoratedLabel]] `tail` segment in a tree though this is unconventional.
  - If the [[WMenu]] type is `COLUMN` then all WSubMenu openers and [[WMenuItem]]s should consist of a text explanation which should be added to the [[WDecoratedLabel]] `body` segment and an optional iconic [[WImage]] (or theme icon) which should be added to the [[WDecoratedLabel]] `head` segment.

### Adding other content to the WSubMenu

In general it is poor practice to add any content other than a single image and a single piece of text to a WSubMenu's [[WDecoratedLabel]]. In particular nothing should be added to the [[WDecoratedLabel]] tail component for any WSubMenu unless that WSubMenu is in a [[WMenu]] of type `TREE`. In all other cases the tail component may become reserved for displaying the sub-menu opener indicator.

## Related components

  - [[WMenu]]
  - [[WMenuItem]]

## Further information

  - [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WSubMenu.html);
  - [[Responsive design]];
  - [[List of WComponents]];
  - [WAI-ARIA authoring practices for a menu](https://www.w3.org/TR/wai-aria-practices/#menu).
