WAbbrText is a component used to create abbreviations and acronyms. WAbbrText should be used for _the first use of_ an abbreviation or acronym in any view where that abbreviation may not be familiar to users without expansion. It is optional for other instances of the same abbreviation in the same view or for common abbreviations.

<!-- TOC depthFrom:2 depthTo:4 withLinks:1 updateOnSave:0 orderedList:0 -->

 - [Accessibility](#accessibility)
  - [Specifying abbreviations](#specifying-abbreviations)
  - [Do not use for dates](#do-not-use-for-dates)
- [HTML Output](#html-output)
- [Screen shot of a typical use](#screen-shot-of-a-typical-use)
- [Where WAbbrText may be used](#where-wabbrtext-may-be-used)
- [Example](#example)
- [Lists of abbreviations](#lists-of-abbreviations)
- [Related Components](#related-components)
- [Further information](#further-information)

<!-- /TOC -->

## Accessibility

WAbbrText should have a description/expansion text the first time it appears in any view.

The expansion is set using `setToolTip(String)`:

```java
WAbbrText abbr = new WAbbrText("WYSIWYG");
abbr.setToolTip("what you see is what you get");

// or set the expansion in the constructor
WAbbrText abbr = new WAbbrText("WYSIWYG", "what you see is what you get");
```

### Specifying abbreviations

The `toolTip` property provides the expansion of the abbreviation and **must** be explicitly specified for each use of WAbbrText. It is output as the title attribute of the [abbr element](https://html.spec.whatwg.org/multipage/semantics.html#the-abbr-element); therefore the `toolTip` may only contain the expansion of the abbreviation:

> The attribute, if specified, must contain an expansion of the abbreviation, and nothing else.<br>
> [Specification](https://html.spec.whatwg.org/multipage/semantics.html#the-abbr-element)

The `toolTip` property is limited to simple strings.

### Do not use for dates

It is common to use an [abbr element](https://html.spec.whatwg.org/multipage/semantics.html#the-abbr-element) to expand human-readable dates in an unambiguous format. This may harm the accessibility of your application and, therefore, is considered a poor practice; the use of WAbbrText for this purpose is discouraged. Dates should be implemented using [[WDateField]] which, when read-only, uses a [time element](https://html.spec.whatwg.org/multipage/semantics.html#the-time-element) for this purpose.

## HTML Output

WAbbrText outputs a [HTML abbr element](https://html.spec.whatwg.org/multipage/semantics.html#the-abbr-element).

## Screen shot of a typical use

![Screen shot of an abbreviation in a hover state](img/WAbbrText.png)

## Where WAbbrText may be used

WAbbrText may be added to any container WComponent without concern for context as WAbbrText always outputs nothing or an element with a content type of phrasing content and is not interactive content.

## Example

A simple use of WAbbrText may be as follows in which an abbreviation is added to the content of a [[WLabel]].

```java
WAbbrText abbr = new WAbbrText("CIN", "Customer Identification Number");

WLabel label = new WLabel();
label.add(abbr);
```

## Lists of abbreviations

WAbbrText may get its data from a lookup table for use as a repeated component in [[WRepeater]], a column in [[WTable]] or in [[WList|WPanel ListLayout]]; or added to a [[ListLayout|WPanel ListLayout]]. For use in these conditions the methods [`setTextWithCode`](http://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WAbbrText.html#setTextWithCode-java.lang.Object-) and [`setTextWithDesc`](http://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WAbbrText.html#setTextWithDesc-java.lang.Object-) are provided to allow the WAbbrText to be populated from a code table. The following snippet shows the use of `setTextWithCode` on a list of WAbbrText components added to a [[ListLayout|WPanel ListLayout]].

```java
// given a table provided through an implementation of
// com.github.bordertech.wcomponents.util.LookupTable by
// com.github.bordertech.wcomponents.util.Factory; and a
// WPanel with a ListLayout:
LookupTable lookup = Factory.newInstance(LookupTable.class);
WAbbrText abbr;

for (Object entry : lookup.getTable("table_name")) {
  abbr = new WAbbrText();
  abbr.setTextWithCode(entry);
  listPanel.add(abbr);
}
```

## Related Components

- [[WText]]
- [[WStyledText]]

## Further information

- [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WAbbrText.html);
- [HTML Specification](https://html.spec.whatwg.org/multipage/semantics.html#the-abbr-element);
- [[List of WComponents]].
