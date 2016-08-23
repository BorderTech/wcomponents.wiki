WDefinitionList is a component for creating a read-only list of key:value(s) pairs. This is a one-to-one match with a HTML dl element in which the terms become the HTML dt elements and the data becomes the HTML dd elements.

<!-- TOC depthFrom:2 depthTo:4 withLinks:1 updateOnSave:0 orderedList:0 -->

- [HTML output](#html-output)
- [The definition list terms](#the-definition-list-terms)
	- [Term content restriction](#term-content-restriction)
- [The definition list data](#the-definition-list-data)
	- [Data components](#data-components)
- [Margins](#margins)
- [Using WDefinitionList](#using-wdefinitionlist)
	- [Read only and editable version of form segments](#read-only-and-editable-version-of-form-segments)
- [UI Properties](#ui-properties)
	- [The type property](#the-type-property)
- [Related components](#related-components)
- [Further information](#further-information)

<!-- /TOC -->

## HTML output

A WDefinitionList outputs a HTML dl element. A definition list is non-phrasing content and must not be used in any context which forbids this content category.

## The definition list terms

The terms create the HTML dt Elements and are restricted to plain text. This is a restriction on the HTML content model for dt but one which provides improved accessibility and usability compared to a rigorous application of the content model and is slightly closer to the HTML4.01/XHTML1.0 content model of a dt element. This restriction is also a performance issue as it improves the Java performance compared with allowing arbitrary WComponent content within the term.

### Term content restriction

We are aware that this restriction on a WDefinitionList term is extremely restrictive compared with the allowed HTML. This content restriction was determined from the original use-cases provided when creating WDefinitionList. As with all WComponents we are open to requests to modify this. Go open an issue and let's discuss your requirements!

## The definition list data

The data elements of each term may contain any WComponent. There may be layout implications if large or complex component sets are added to data elements with some layouts (as determined by the `type` property). A data component _should not_ consist solely of one or any combination of [[WComponents without UI artefacts]] and any term **must never** have all of its data components be any one or combination of [[WComponents without UI artefacts]].

If your definition list contains WComponents which output [[interactive form components|WComponent form controls]] you may be better served using a [[WFieldLayout]] rather than a WDefinitionList.

### Data components
Since the data element can contain other WComponents it is possible to style the data's text using [[WStyledText]].

## Margins

WDefinitionList is a [[marginable|Margin]] component.

## Using WDefinitionList

A WDefinitionList is only appropriate for laying out none-interactive read-only content. If your application design includes editable and read-only versions of [[input components|WComponent form controls]] these should be specified using the interactive versions of the relevant WComponents within a [[WFieldLayout]]. The read-only version of this form segment can then be indicated by setting the `readOnly` property of each interactive WComponent in the [[WFieldLayout]].

### Read only and editable version of form segments
Specifying read-only versions of editable form segments in this way will provide application developers with the most efficient mechanism for developing the UI in a reusable and easily maintainable way and ensure your application's edit and view screens have the least possible probability of getting out of sync.

## UI Properties

The following are the properties of WDefinitionList which are available for manipulation within an application and which have a UI consequence.

### The type property

This property is used to specify the layout paradigm for the definition list. Available settings are:

* not set: the output will be a default definition list as determined by the user agent.
* `FLAT`: the terms and data are arranged horizontally. Each term is moved away from the preceding term's data elements by a larger space than that which separates a term from its data. If a `FLAT` WDefinitionList's content reaches the right edge of its contain it will wrap at an element break which may result in data appearing to be orphaned from its term.
* `COLUMN`: the definition list is arranged in two columns, the first containing the terms and the second the data. Each data element associated with a term occupies a unique block in the data column. The widths of each column are currently fixed in the theme but see [issue 181](https://github.com/BorderTech/wcomponents/issues/181) for a proposal to change this.
* `STACKED`: The terms and data are arranged in a single stack. Each data element associated with a term occupies a unique block in the column.

## Related components

* [[WFieldLayout]]
* [[WList|WPanel ListLayout]]
* [[ListLayout|WPanel ListLayout]]

## Further information

* [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WDefinitionList.html);
* [SchemaDoc](https://bordertech.github.io/wcomponents/schema/definitionList_xsd.html);
* [HTML Specification](https://html.spec.whatwg.org/multipage/semantics.html#the-dl-element);
* [[List of WComponents]].
