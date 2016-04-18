Throughout this document a [[WPanel]] with the type property of `CHROME` is referred to as a `CHROME` panel.

## The purpose of `CHROME` panel

The `CHROME` panel is used to delineate a major section of an application and is interchangeable with [[WSection]]. In many cases it is more appropriate to use a `CHROME` panel than a [[WSection]] because of [[WSection]]'s heavier component weight due to it containing a WDecoratedLabel and a [[WPanel]].

The `CHROME` panel is sectioning content. It restarts the document tree and provides a section for assistive technologies. In this case the panel title is exposed as a heading and is a h1 Element.

`CHROME` panels should not be used as generic containers or as a replacement for [[WFieldSet]] to group form controls. In cases where the content consists of a semantically related group of label:input pairs a [[WFieldSet]] should be used to group the content.

`CHROME` panels and [[WSection]]s may be nested to any depth but it is recommended that a screen have no more than three levels of these combined components.

## The panel title

The title of a `CHROME` panel is set from the [[WPanel]]'s title property and is a simple String. It cannot contain any other components and should not contain HTML. If other components are required in the heading then a [[WSection]] should be used.

If a [[WSkipLinks]] component is added to a view then the panel title is used to create a skip link if the [[WPanel]] also has its `accessKey` property set. The panel title should provide an appropriate and meaningful title for the content of the [[WPanel]] and must be explicitly specified for each `CHROME` panel in a UI.

If a `CHROME` panel does not have a panel title it will still have a placeholder for the title. That title is determined by the theme and will **never** be the title you want your panel to have.

## Appearance

The `CHROME` [[WPanel]] is a decorated panel which exposes a title. There is no indication of what this decoration is in the JAVA documentation because it is entirely in the remit of the theme.

### Chrome panels and Menu bars

If a [[WPanel]] of Type `CHROME` (or [[WSection]]) contains simple content and the first WComponent added to that content is a [[WMenu]] of `Type.BAR` then the menu is placed so that it appears to be "docked" to the panel.

## Further information

* [[WPanel]];
* [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WPanel.html);
* [SchemaDoc](https://bordertech.github.io/wcomponents/schema/panel_xsd.html);
* [[List of WComponents]].
