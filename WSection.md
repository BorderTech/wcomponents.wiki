WSection is a component used to create discrete major sections in pages. These sections must have a meaningful heading. It is similar to [[WPanel]] of type `CHROME` but allows some other components to be placed into the heading element whereas [[WPanel]] of type `CHROME` allows only text in the heading.

## HTML output

A WSection outputs a HTML section Element. WSection outputs non-phrasing content and must not be placed in WComponents which must only contain phrasing content.

### The Heading component

The [[WDecoratedLabel]] outputs a HTML header element containing a div element for each of the WDecoratedLabel's head and tail and a h1 element for the body. The head and tail can contain any other WComponent whereas the body may only contain text or WComponents which output phrasing content (as per [[WHeading]]).

## UI Properties

The following are the properties of WSection which are available for manipulation within an application and which have a UI or interaction consequence.

### The mode property

WSection has an optional `mode` of `LAZY` in which the label and content are only present if the WSection is not hidden. The label and content will be fetched using AJAX if and when the WSection is first made visible.

### The hidden property

A WSection may be hidden on page load. When hidden the WSection is not available to any compliant user agent. It is present in the source and is not obscured in any way. This property is determined by a [[WSubordinateControl]]. When a WSection is hidden its heading and all of its content is hidden. If a WSection has a `mode` of `LAZY` then its content will be fetched only if it is made visible.

## Margins

WSection is a [[marginable|Margin]] component.

## Interaction with WPanel

WSection has a mandatory [[WPanel]] child component which is used to hold and lay out the section's content. For most uses this [[WPanel]] should not have its `type` property set. The [[WPanel]] child should **never** have its type set to `CHROME` or `ACTION`.

WSection and [[WPanel]] of type `CHROME` are stylistically and semantically virtually interchangeable.

## Related Components

* [[WPanel]]

## Further information

* [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WSection.html);
* [SchemaDoc](https://bordertech.github.io/wcomponents/schema/section_xsd.html);
* [[List of WComponents]].
