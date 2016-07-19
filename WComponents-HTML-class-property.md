<!-- TOC depthFrom:2 depthTo:3 withLinks:1 updateOnSave:0 orderedList:0 -->

- [Inbuilt classes](#inbuilt-classes)
- [Using custom class values](#using-custom-class-values)
	- [Accessibility](#accessibility)
- [Further information](#further-information)

<!-- /TOC -->
The htmlClass property is an optional String property which may be used to add extra value(s) to the class attribute of the outermost element in the components's rendered HTML. It may then be used to apply styling or functionality which is custom to a particular application rather than built into a WComponents theme. Any WComponent which outputs a UI artefact may have a custom class applied to it.

This string property may include whitespace in which case each 'word' becomes a class. If, for example, the method is called thus: `setHtmlClass("foo bar")` then the output element will have a class attribute which includes " foo bar" and a CSS selector `.foo.bar` may be used. If to take the example further the WComponent is a [[WButton]] (has a default class value of `wc-button`) then the CSS selector _could_ be `.wc-button.foo.bar`

The method `getHtmlClass()` returns the value as set. It _does not_ return a CSS selector. The possibility of adding a method to access CSS selectors for components is under consideration and your views are welcome.

``` java
// Given a WComponent (let us assume a WTextField)
WTextField givenNameField = new WTextField();
// set a classname which I can use as a hook
givenNameField.setHtmlClass("mycustomclass");
```

Given the sample above CSS could be applied to change the appearance of the [[WTextField]]'s rendered input element.

``` css
.mycustomclass:focus {
	outline: 3px solid red; /* makes the input _really_ stand out! */
}
```

An overloaded setter is available to use the values of the [[HtmlClassProperties]] enum.

``` java
WButton button = new WButton("Search");
button.setHtmlClass(HtmlClassProperties.ICON_SEARCH_BEFORE);
```

For more information about attaching CSS to an application and inbuilt HTML class names see [[Adding custom CSS]].

## Inbuilt classes
Most WComponents HTML output already contains a class attribute containing one or more values as outlined in [[Theme class name conventions]]. Commonly used (or requested) values are exposed using [[HtmlClassProperties]].

## Using custom class values
In many cases it should not be necessary to attach custom HTML classes to a WComponent. They may be useful though for implementing custom style or functionality. One common scenario is to attach a custom class property to screen level layout components to allow for effective responsive design. Many applications have requested common iconography so helpers for applying icon classes are provided in [[HtmlIconUtil]].

### Accessibility
Wherever a custom class is used to change the design or functionality of a component it is the application designer's and developer's joint and several responsibility to ensure that the application remains accessible.

## Further information
* [[WComponents ID property]]
* [[Theme class name conventions]]
* [[HtmlClassProperties]]
* [[HtmlIconUtil]]
* [[List of WComponents]]
