WStyledText is a component used to output text to which one of a small set of styles may be applied. The supported styles are those which were requested to solve particular use-cases and which have a semantic rather than merely decorative meaning.

## Usability, Accessibility and styled text

There are several well known usability and accessibility issues surrounding styling text. These are circumvented by careful determination of styles and restriction on certain combinations of properties. For further discussion of usability suggestions regarding text formatting see [usability.gov text appearance](http://www.usability.gov/pdfs/chapter11.pdf) (PDF, 11MB).

### Emphasised Text

Emphasised text rendered in a HTML strong element. You should avoid specifying emphasised text for any output which may be more than a few words (for example the output of a WTextArea) as it does reduce readability of large blocks of text.

### Priority indicators

WStyledText supports `type` property values for indicating high, medium and low priority indicators. These are commonly output using coloured text but this poses significant accessibility problems and is in direct contravention of WCAG 2.0 level A guidelines. Therefore priority indicators are set using an alternative but not colour-dependant means.

### Paragraphs

If a potentially large block of text is to be output then specifying the space property PARAGRAPHS will convert line breaks in the text to HTML paragraph (P) elements. This will improve the readability of the text.

## HTML output

The HTML element output by WStyledText is determined by a combination of the type and space properties. It may be any of:

* a HTML span element;
* a HTML strong element;
* a HTML del element;
* a HTML ins element;
* one or more HTML p elements;
* a HTML pre element; or
* a simple text node.

To determine the output element:

* if the `space` property is `PARAGRAPHS` then the output will be a HTML p Element for each text node of the input;
* if the `space` property is `PRESERVE` then the output will be a HTML pre Element;
* if the `space` property is not specified then:
  * if the `type` property is `PLAIN` or not specified the content is output as plain text and is a text node;
  * if the `type` property is `HIGH_PRIORITY` the output will be a HTML strong element;
  * if the `type` element is `MEDIUM_PRIORITY` the output will be a HTML em element;
  * if the `type` property in `EMPHASISED` the output will be a HTML strong element;
  * if the `type` property in `INSERT` the output will be a HTML ins element;
  * if the `type` property in `DELETE` the output will be a HTML del element;
* in all other cases the output will be a HTML span element.

### Determining the content category

If the output element is a HTML p element or a HTML pre element then the WStyledText has non-phrasing content and may not be placed in any WComponents which must only contain phrasing content. In all other cases the content category is phrasing content and the WStyledText may be placed in the content of any other WComponent.

## UI Properties

The following are the properties of WStyledText which are available for manipulation within an application and which have a UI or interaction consequence.

### The type property

The `type` property effects the output element as described above but also determines the decorative style of the text. Available settings for the `type` property are:

* `PLAIN` - no style is applied and this is the default (used in conjunction with the space property but does not need to be specified);
* `HIGH_PRIORITY` - for indicating high priority content;
* `MEDIUM_PRIORITY` - for indicating medium priority content;
* `LOW_PRIORITY` - for indicating low priority content;
* `EMPHASISED` - for providing emphasized text;
* `INSERT` - for marking inserted text;
* `DELETE` - for marking deleted (or soft-deleted) text;
* `ACTIVE_INDICATOR` - not defined;
* `MATCH_INDICATOR` - not defined.

### The space property

This property is used to set whitespace features in WStyledText. The supported values are:

* `PRESERVE` - all whitespace is preserved and the text is monospaced;
* `PARAGRAPHS` - The content of the WStyledText is broken up into one or more paragraphs which are then styled according to the type property. Paragraphs are created at each new line character in the text.

## Related Components

* [[WAbbrText]]
* [[WText]]

## Further information

* [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WStyledText.html);
* [SchemaDoc](https://bordertech.github.io/wcomponents/schema/text_xsd.html);
* [[List of WComponents]].
