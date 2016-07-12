HtmlIconClassUtil is a utility class which supplies helpers to set theme-based icons to components using `setHtmlClass` (see [[WComponents HTML class property]]).

These helpers use className strings derived from [[HtmlClassUtil]].

<!-- TOC depthFrom:2 depthTo:3 withLinks:1 updateOnSave:0 orderedList:0 -->

- [Static Strings](#static-strings)
- [Helper methods](#helper-methods)
- [Using HtmlIconClassUtil](#using-htmliconclassutil)
- [Related topics](#related-topics)
- [Further information](#further-information)

<!-- /TOC -->

## Static Strings
The utility class exposes the icon positioning classNames as strings for use in `setHtmlClass(String)` without having to manually call `toString()` on the [[HtmlClassUtil]]`.HtmlClassName` enum value. The available strings are:

* `CLASS_ICON` returns the String value of [[HtmlClassUtil]]`.HtmlClassName.ICON`;
* `CLASS_ICON_BEFORE_CONTENT` returns the String value of [[HtmlClassUtil]]`.HtmlClassName.ICON_BEFORE`;
* `CLASS_ICON_AFTER_CONTENT` returns the String value of [[HtmlClassUtil]]`.HtmlClassName.ICON_AFTER`;

These are provided for convenience but it may be easier to use an icon helper method as shown below.

## Helper methods
The utility class provides helpers to convert a String icon class name (such as from [Font Awesome](http://fontawesome.io)) to a className string which can be used to position an icon in a component. These methods make it easier to apply custom icons to components. The following snippet shows how to use these methods to attach a [filter icon from Font Awesome](http://fontawesome.io/icon/filter/) to a [[WButton]].

``` java
// ... It is probably a good idea to put references to
// HTML className strings somewhere central
private final String faFilterIcon = "fa-filter";
//...

WButton filterButton = new WButton("\u200b");
filterButton.setAccessibleText("Filter results");
// attach a filter icon to the button.
button.setHtmlClass(HtmlIconClassUtil.getIconClasses(faFilterIcon));

filterButton = new WButton("Filter results");
// put the icon before text content
button.setHtmlClass(HtmlIconClassUtil.getIconClasses(faFilterIcon, HtmlIconClassUtil.IconPosition.BEFORE));
// OR put the icon after text content
button.setHtmlClass(HtmlIconClassUtil.getIconClasses(faFilterIcon, HtmlIconClassUtil.IconPosition.AFTER));
```

## Using HtmlIconClassUtil
`setHtmlClass(String)` is available on all WComponents but some components should not haveicons applied to them.

The icons will not work with any component which outputs a [[simple form control|WComponent form controls]] (such as [[WTextField]]) or [[WProgressBar]]. They may also interfere with inbuilt iconography under some, fortunately unusual, circumstances.

It is recommended that icons be applied to:
* [[WButton]]
* [[WLink]]
* [[WLabel]]
* [[WDecoratedLabel]]
* [[WStyledText]]
* [[WMenuItem]]
* [[WTab]]

Icons may have unexpected results if applied to [[compound form controls|WComponent form controls#wcomponents-which-output-complex-form-controls]], [[WSubMenu]], [[WTabSet]] [[WPanel]] or [[WMenu]]. Icons _may_ interfere with, or more likely be overridden by, inbuilt iconography if applied to the [[WDecoratedLabel]] associated with a [[WSubMenu]] or [[WCollapsible]].

## Related topics
* [[HtmlClassUtil]]
* [[WComponents HTML class property]]
* [[Theme class name conventions]]
* [[Adding custom CSS]]

## Further information
* [Font Awesome](http://fontawesome.io)
* [[List of WComponents]]
