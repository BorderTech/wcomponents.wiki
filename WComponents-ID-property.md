<!-- TOC depthFrom:2 depthTo:3 withLinks:1 updateOnSave:0 orderedList:0 -->

- [Setting a custom ID attribute](#setting-a-custom-id-attribute)
	- [Custom IDs, Immutable IDs and duplicate IDs](#custom-ids-immutable-ids-and-duplicate-ids)
- [Naming contexts](#naming-contexts)
- [Further information](#further-information)

<!-- /TOC -->
Any WComponent which outputs an identifiable UI artefact may have a custom ID applied to it. It is not mandatory to set IDs on components. If a WComponent _needs_ an ID then the framework will generate a unique identifier if one is not set. It may, under certain circumstances, be advantageous to set specific (custom) IDs for some components. If relying on older or lower-quality automated testing tools for example it may be difficult to access particular components unless their ID is known.

The ID of a component is output as the `id` attribute in its rendered XML. This in turn becomes the `id` attribute of the outermost element in the component's rendered HTML.

## Setting a custom ID attribute

If a custom ID is required it can be set on a component using `setIdName(String id)`. The format for IDs is slightly restricted compared to the HTML id attribute and XML Schema id Type. In WComponents an ID:

* **must** be able to be included in an XML document as an attribute of type [ID](https://www.w3.org/TR/xmlschema-2/#ID);
* **must not** cause potential clashes with generated IDs; and
* **must not** be in a form which would require extensive escaping to use in CSS or a JavaScript query selector.

To make it easier for application specifiers and developers to meet these conditions `setIdName(String id)` restricts the format of the String arg which is acceptable to a regular expression. The default value of this is: `[a-zA-Z][0-9a-zA-Z_]*`. In a form fit for humans this is:

> At least one Latin 1 letter followed by ZERO or more Latin 1 letters or numbers or UNDERSCORE (\_) characters.

``` java
// Given a WComponent (let us assume a WTextField)
WTextField givenNameField = new WTextField();
// set an ID which makes sense to me.
givenNameField.setIdName("Given_Name_Field");
```

### Custom IDs, Immutable IDs and duplicate IDs

IDs must be unique, therefore it is important that a custom ID does not appear more than once in any given view. To overcome this WComponents uses naming contexts, including [[WNamingContext]], to provide a region of a view which has a particular name. This may appear to change what should have ben a "static" custom ID but the rules for ID generation are not complex.

Using naming contexts, preventing ID duplication, determining IDs and methods for ensuring immutable IDs are outlined in detail in [[WNamingContext]].

## Naming contexts

WComponents containers may implement the concept of a [[Naming context|WNamingContext]]. A [[Naming context|WNamingContext]] allows reuse of components without the problem of clashing IDs. All [[WRepeater]] and [[WTable]] components contain an inbuilt naming context. For further information see [[WNamingContext]].

## Further information

* [JavaDoc](http://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/AbstractWComponent.html#setIdName-java.lang.String-);
* [[WNamingContext]]
* [[WComponents HTML class property]];
* [[List of WComponents]].
