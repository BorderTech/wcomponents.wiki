WAbbrText is a component used to create abbreviations and acronyms.

## HTML Output

WAbbrText outputs:

* a [HTML abbr element](https://html.spec.whatwg.org/multipage/semantics.html#the-abbr-element) if it has content and a description;
* a [HTML span element](https://html.spec.whatwg.org/multipage/semantics.html#the-span-element) if it has content but no description; or
* nothing if it has no text content.

### Screen shot of a typical use

![Screen shot of an abbreviation in a hover state](img/WAbbrText.png)

## UI-related Properties
### The description property

The description property provides the expansion of the abbreviation and **must** be explicitly specified for each use of WAbbrText.

It is exposed as an XML attribute and is therefore limited to simple strings. It is output as the title attribute of the abbreviation.

## Where WAbbrText may be used

WAbbrText always outputs nothing or an element with a content type of phrasing content and is not interactive content. Therefore WAbbrText may be added to any container WComponent without concern for context.

## Related Components

* [[WText]]
* [[WStyledText]]

## Further information

* [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WAbbrText.html);
* [SchemaDoc](https://bordertech.github.io/wcomponents/schema/abbr_xsd.html);
* [HTML Specification](https://html.spec.whatwg.org/multipage/semantics.html#the-abbr-element);
* [[List of WComponents]].
