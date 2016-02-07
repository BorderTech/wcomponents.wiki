Any WComponent which outputs an identifiable UI artefact may have a custom ID applied to it. If a custom ID is not set then WComponents will generate an ID for all components which require one.

## Setting a custom ID attribute

An ID attribute is merely a string but WComponents sets certain constraints so help prevent ID clashes:

* must not be a zero-length String.
* the first character must be a letter;
* underscore (`_`) as the first character is reserved by the framework; and
* subsequent characters must be a letter, a digit or an underscore (`_`).

## Naming contexts

WComponents containers may implement the concept of a [[Naming context|WNamingContext]]. A [[Naming context|WNamingContext]] allows reuse of components without the problem of clashing IDs. All [[WRepeater]] and [[WTable]] components contain an inbuilt naming context. For further information see [[WNamingContext]].

## Further information

* [JavaDoc](http://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/AbstractWComponent.html#setIdName-java.lang.String-);
* [[WNamingContext]]
* [[WComponents HTML class property]];
* [[List of WComponents]].