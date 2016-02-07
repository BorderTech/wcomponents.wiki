Most WComponents extend AbstractWComponent and so have a lot of common properties. Many of these properties are discussed in the individual entries for each component.



## The id Property

It is not mandatory to set IDs on components. If a WComponent _needs_ an ID then the framework will generate a unique identifier if one is not set. It may, under certain circumstances, be advantageous to set specific (custom) IDs for some components. If relying on older or lower-quality automated testing tools for example it may be difficult to access particular components unless their ID is known.

The ID of a component is output as the `id` attribute in its rendered XML. This in turn becomes the `id` attribute of the outermost element in the component's rendered HTML.

### Setting a custom ID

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

## The toolTip property

The toolTip property is an optional piece of text which can be used to provide a title attribute to the component's output element. This is then exposed in some user agents as a hover-effect "tool tip". Some [[form control components|WComponent form controls]] _may_ be able to use a toolTip instead of a label if it is _impossible_ to place a [[WLabel]] into the UI. If this is the case it will be noted in the documentation for each individual WComponent.

The use of the toolTip property is _controversial_ as it may be seen to discriminate against some users. Users who, for example, use a keyboard rather than a mouse but do not use a screen-reader or other assistive technology may not have access to information in a toolTip. Any information in a toolTip must, therefore, be available by context to these users. This can make it rather difficult to use a toolTip.

As a general rule of thumb a toolTip _should not_ contain information vital to the understanding of the function or use of a control. It should, rather, be used to provide additional context to users who may have trouble determining all aspects of the function by sight.

``` java
// Given a WComponent (let us assume a WButton)
WTextField givenNameField = new WButton("Reload");
// The tooltip can give further context to the button.
givenNameField.setToolTip("Reloads the user details section.");
```
