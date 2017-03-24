[[WPanel]] of `Type.ACTION `is a special use WPanel and is being phased out in favour of [[WSection]]. It is **strongly recommended** that this Type of [[WPanel]] is no longer used.

<!-- TOC depthFrom:2 depthTo:4 withLinks:1 updateOnSave:0 orderedList:0 -->

- [The purpose of Type.ACTION](#the-purpose-of-typeaction)
- [Appearance](#appearance)
	- [The panel heading](#the-panel-heading)
	- [Docking menu bars](#docking-menu-bars)
- [HeadingLevels in content](#headinglevels-in-content)
- [Further information](#further-information)

<!-- /TOC -->

Throughout this document a [[WPanel]] with the [[`Type` property|WPanel#the-type-property]] of `ACTION` is referred to as a `ACTION` panel.

## The purpose of Type.ACTION

**Note**: for **almost all** purposes it is better to use [[WSection]] than [[WPanel]] `Type.ACTION`.

The `ACTION` panel is used to delineate a major section of an application which includes the primary action for the current view. In most cases it is more appropriate to use a [[WSection]]. `ACTION` panels and [[WSection]]s may be nested to any depth but it is recommended that a screen have no more than three levels of these combined components and **no more than one** `ACTION` panel.

The `ACTION` panel is sectioning content. It restarts the document tree and provides a section for assistive technologies. In this case the panel title is exposed as a heading and is a h1 element. This is done to make it easier to determine [[WHeading]] and [[WCollapsible]] [[HeadingLevel]] settings for parts of a complex UI where units of the UI are developed in isolation or reused.

`ACTION` panels should not be used as generic containers or as a replacement for [[WFieldSet]] to group form controls. In cases where the content consists of a semantically related group of label:input pairs a [[WFieldSet]] should be used to group the content.

## Appearance

The `ACTION` [[WPanel]] is a decorated panel which exposes a title. This is the only documentation of the appearance of [[WPanel]] `Type.ACTION` ever provided in the Java API. There is no indication of what this decoration is in the JAVA documentation because it is entirely in the remit of the theme.

![WPanel of Type ACTION in the default theme for version 1.2.6](img/WPanel-action.png)

### The panel heading

The heading of a `ACTION` panel is set from the [[WPanel]]'s [[title property|WPanel#the-title-property]] and is a simple String. The heading cannot contain any other components and should not contain HTML. If other components are required in the heading then a [[WSection]] must be used.

![WPanel of Type ACTION in the default theme for version 1.2.6](img/WPanel-action.png)

The panel heading should provide an appropriate and meaningful title for the content of the [[WPanel]] and must be explicitly specified for each `ACTION` panel in a UI. The [[title property|WPanel#the-title-property]] is **mandatory** for a `ACTION` panel. If a `ACTION` panel does not have a panel title it will still have a placeholder for the title. That placeholder is determined by the theme and will **never** be the title you want your panel to have.

![WPanel of Type ACTION with no title](img/WPanel-action-notitle.png)

If a [[WSkipLinks]] component is added to a view and the [[WPanel]] also has its [[`accessKey` property|WPanel#the-accesskey-property]] set then the [[title|WPanel#the-title-property]] is used to create a skip-link.

### Docking menu bars

Under some circumstances a [[WMenu]] of [[`MenuType.BAR`|WMenu#the-type-property]] may be positioned so that it appears to be [["docked" to the panel|WMenu#docking-menu-bars]].

![WPanel with a docked WMenu](img/WPanel-action-docked-menu.png)

For more details see [[WMenu - docking menu bars|WMenu#docking-menu-bars]].

## HeadingLevels in content

If a [[WHeading]] or [[WCollapsible]] (with its [[HeadingLevel]] set) is placed into the [[WPanel]] it should have a [[HeadingLevel]] set appropriately. The highest level of heading **must** use `HeadingLevel.H2`. The [[WPanel title|WPanel#the-title-property]] produces a [h1 element](https://html.spec.whatwg.org/multipage/semantics.html#the-h1,-h2,-h3,-h4,-h5,-and-h6-elements) which provides the context for the [h2](https://html.spec.whatwg.org/multipage/semantics.html#the-h1,-h2,-h3,-h4,-h5,-and-h6-elements).

## Further information

  - [[WPanel]];
  - [[WPanel Type CHROME]];
  - [[WSection]];
  - [[List of WComponents]].
