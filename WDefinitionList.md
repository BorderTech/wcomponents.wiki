WDefinitionList is a component for creating a read-only list of key:value(s) pairs. This is a one-to-one match with a [HTML dl element](https://html.spec.whatwg.org/multipage/semantics.html#the-dl-element) in which the terms become the [HTML dt elements](https://html.spec.whatwg.org/multipage/semantics.html#the-dt-element) and the data becomes the [HTML dd elements](https://html.spec.whatwg.org/multipage/semantics.html#the-dd-element) .

<!-- TOC depthFrom:2 depthTo:4 withLinks:1 updateOnSave:0 orderedList:0 -->

- [Using WDefinitionList](#using-wdefinitionlist)
	- [Read only and editable version of form segments](#read-only-and-editable-version-of-form-segments)
	- [Naming contexts](#naming-contexts)
- [Creating WDefinitionList](#creating-wdefinitionlist)
- [Sample screen captures](#sample-screen-captures)
- [HTML output](#html-output)
	- [The definition list terms](#the-definition-list-terms)
	- [The definition list data](#the-definition-list-data)
- [Margins](#margins)
- [Layouts](#layouts)
- [Related components](#related-components)
- [Further information](#further-information)

<!-- /TOC -->

## Using WDefinitionList

A WDefinitionList is only appropriate for laying out none-interactive read-only content. If your application design includes editable and read-only versions of [[input components|WComponent form controls]] these should be specified using the interactive versions of the relevant WComponents within a [[WFieldLayout]]. The read-only version of this form segment can then be indicated by setting the `readOnly` property of each interactive WComponent in the [[WFieldLayout]].

### Read only and editable version of form segments

Specifying read-only versions of editable form segments in this way will provide application developers with the most efficient mechanism for developing the UI in a reusable and easily maintainable way and ensure your application's edit and view screens have the least possible probability of getting out of sync.

### Naming contexts

WDefinitionList may be used to create a [[naming context|WNamingContext#using-naming-contexts]] rather than using a separate [[WNamingContext]].

## Creating WDefinitionList

WDefinitionList has two simple constructors. The default constructor creates a WDefinitionList with the default [layout](#layouts). There is an alternate constructor used to specify a [layout](#layouts).

``` java
// a default WDefinitionList
WDefinitionList defaultList = new WDefinitionList();
// a stacked list
WDefinitionList stackedList =
    new WDefinitionList(WDefinitionList.Type.STACKED);
```

## Sample screen captures

  - WDefinitionList with default [layout](#layouts) (as seen in Google Chrome on OS X)

    ![Default definition list](img/WDefinitionList.png)

  - WDefinitionList with `FLAT` [layout](#layouts)

    ![Flat definition list](img/WDefinitionList-flat.png)

  - WDefinitionList with `COLUMN` [layout](#layouts)

    ![Columnnar definition list](img/WDefinitionList-column.png)

  - WDefinitionList with `STACKED` [layout](#layouts)

    ![Stacked definition list](img/WDefinitionList-stacked.png)

## HTML output

A WDefinitionList outputs a [HTML dl element](https://html.spec.whatwg.org/multipage/semantics.html#the-dl-element). A definition list is non-phrasing content and must not be used in any context which [[forbids this content category|WComponent content models#components-which-require-phrasing-content]].

### The definition list terms

The terms create the [HTML dt elements](https://html.spec.whatwg.org/multipage/semantics.html#the-dt-element) and are restricted to plain text. This is a restriction on the HTML content model for dt but one which provides improved accessibility and usability compared to a rigorous application of the content model and is slightly closer to the HTML4.01/XHTML1.0 content model of a dt element.

We are aware that this restriction on a WDefinitionList term is extremely restrictive compared with the allowed HTML. This content restriction was determined from the original use-cases provided when creating WDefinitionList. As with all WComponents we are open to requests to modify this. Go open an issue and let's discuss your requirements!

### The definition list data

The data elements of each term form the list's [HTML dd elements](https://html.spec.whatwg.org/multipage/semantics.html#the-dd-element) and may contain any WComponent. There may be layout implications if large or complex component sets are added to data elements with some layouts (as determined by the `type` property). A data component _should not_ consist solely of one or any combination of [[WComponents without UI artefacts]] and any term **must never** have all of its data components be any one or combination of [[WComponents without UI artefacts]].

If your definition list contains WComponents which output [[interactive form components|WComponent form controls]] you _may_ be better served using a [[WFieldLayout]] rather than a WDefinitionList.

## Margins

WDefinitionList is a [[marginable|Margin]] component.

## Layouts

The layout of the WDefinitionList may be altered using the component's `Type` property. Available settings are:

  - `NORMAL` (default): the output will be a default definition list as determined by the user agent.
  - `FLAT`: the terms and data are arranged horizontally. Each term is moved away from the preceding term's data elements by a larger space than that which separates a term from its data. If a `FLAT` WDefinitionList's content reaches the right edge of its contain it will wrap at an element break which may result in data appearing to be orphaned from its term.
  - `COLUMN`: the definition list is arranged in two columns, the first containing the terms and the second the data. Each data element associated with a term occupies a unique block in the data column. The widths of each column are currently fixed in the theme but can be manipulated through [[custom CSS|Adding custom CSS]].
  - `STACKED`: The terms and data are arranged in a single stack. Each data element associated with a term occupies a unique block in the column.

The type may be set using the appropriate [constructor](#creating-wdefinitionlist) or using a setter.

``` java
// a default WDefinitionList
WDefinitionList defaultList = new WDefinitionList();
// a stacked list
WDefinitionList stackedList =
    new WDefinitionList(WDefinitionList.Type.STACKED);

// Setting the type after instantiation.
// Given WDefinitionList 'list':
// to make it FLAT:
list.setType(WDefinitionList.Type.FLAT);
// to make it STACKED:
list.setType(WDefinitionList.Type.STACKED);
// to make it have COLUMN layout:
list.setType(WDefinitionList.Type.COLUMN);
// to restore the default layout after setting a layout:
list.setType(WDefinitionList.Type.NORMAL);
```

## Related components

  - [[WFieldLayout]]
  - [[WList|WPanel ListLayout]]
  - [[ListLayout|WPanel ListLayout]]

## Further information

  - [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WDefinitionList.html);
  - [HTML Specification](https://html.spec.whatwg.org/multipage/semantics.html#the-dl-element);
  - [[List of WComponents]].
