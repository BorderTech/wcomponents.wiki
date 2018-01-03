[[WPanel]] of [[Type.CHROME|WPanel#typechrome]]is a special use [[WPanel]] and is being phased out in favour of [[WSection]]. It is **strongly recommended** that this Type of [[WPanel]] is no longer used.

Throughout this document a [[WPanel]] with the [[Type|WPanel#type]] of [[CHROME|WPanel#typechrome]] is referred to as a [[CHROME|WPanel#typechrome]] panel.

- [The purpose of Type.CHROME](#the-purpose-of-typechrome)
- [Appearance](#appearance)
  - [The panel heading](#the-panel-heading)
  - [Docking menu bars](#docking-menu-bars)
- [HeadingLevels in content](#headinglevels-in-content)
- [Further information](#further-information)


## The purpose of Type.CHROME

**Note**: for **almost all** purposes it is better to use [[WSection]] than [[WPanel]] [[Type.CHROME|WPanel#typechrome]].

The [[CHROME|WPanel#typechrome]] panel is used to delineate a major section of an application and is interchangeable with [[WSection]]. In most cases it is more appropriate to use a [[WSection]].

The [[CHROME|WPanel#typechrome]] panel is sectioning content. It restarts the document tree and provides a section for assistive technologies. In this case the panel title is exposed as a heading and is a h1 element. This is done to make it easier to determine [[WHeading]] and [[WCollapsible]] [[HeadingLevel]] settings for parts of a complex UI where units of the UI are developed in isolation or reused.

[[CHROME|WPanel#typechrome]] panels should not be used as generic containers or as a replacement for [[WFieldSet]] to group form controls. In cases where the content consists of a semantically related group of label:input pairs a [[WFieldSet]] should be used to group the content.

[[CHROME|WPanel#typechrome]] panels and [[WSection]]s may be nested to any depth but it is recommended that a screen have no more than three levels of these combined components.

## Appearance

The [[CHROME|WPanel#typechrome]] [[WPanel]] is a decorated panel which exposes a title. This is the only documentation of the appearance of [[WPanel]] [[Type.CHROME|WPanel#typechrome]] ever provided in the Java API. There is no indication of what this decoration is in the JAVA documentation because it is entirely in the remit of the theme. Illustrated below is a default theme implementation from version 1.2.6.

![WPanel of Type CHROME in the default theme for version 1.2.6](img/WPanel-chrome.png)

### The panel heading

The heading of a [[CHROME|WPanel#typechrome]] panel is set from the [[WPanel]]'s [[title|WPanel#title]] and is a simple String. The heading cannot contain any other components and should not contain HTML. If other components are required in the heading then a [[WSection]] must be used.

![WPanel of Type CHROME in the default theme for version 1.2.6](img/WPanel-chrome.png)

The panel heading should provide an appropriate and meaningful title for the content of the [[WPanel]] and must be explicitly specified for each [[CHROME|WPanel#typechrome]] panel in a UI. The [[title property|WPanel#title]] is **mandatory** for a [[CHROME|WPanel#typechrome]] panel. If a [[CHROME|WPanel#typechrome]] panel does not have a panel title it will still have a placeholder for the title. That placeholder is determined by the theme and will **never** be the title you want your panel to have.

![WPanel of Type CHROME with no title](img/WPanel-chrome-notitle.png)

### Docking menu bars

Under some circumstances a [[WMenu]] of [[MenuType.BAR|WMenu#types]] may be positioned so that it appears to be [["docked" to the panel|WMenu#docking-menu-bars]].

![WPanel with a docked WMenu](img/WPanel-chrome-docked-menu.png)

For more details see [[WMenu - docking menu bars|WMenu#docking-menu-bars]].

## HeadingLevels in content

If a [[WHeading]] or [[WCollapsible]] (with its [[HeadingLevel]] set) is placed into the [[WPanel]] it should have a [[HeadingLevel]] set appropriately. The highest level of heading **must** use `HeadingLevel.H2`. The [[WPanel title|WPanel#title]] produces a [h1 element][h1] which provides the context for the [h2][h1].

## Further information

- [[WPanel]];
- [[WSection]];
- [[WPanel Type ACTION]];
- [[List of WComponents]].

<!-- external links -->
[h1]: https://html.spec.whatwg.org/multipage/semantics.html#the-h1,-h2,-h3,-h4,-h5,-and-h6-elements
