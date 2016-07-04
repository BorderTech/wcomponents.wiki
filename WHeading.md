WHeading is a component for creating headings.

## HTML output

WHeading outputs an element dependent upon its HeadingLevel property. These are h1, h2, h3, h4, h5 or h6 elements.

Any Wcomponent may be added to a WHeading, though it may be inappropriate to add form controls or similar interactive elements since it is difficult to argue that a control forms part of a heading.

WHeading outputs non-phrasing content and must not be placed in WComponents which must only contain phrasing content.

## The HeadingLevel

The [[HeadingLevel]] is used to indicate the level of the heading within the section hierarchy. This is a required property and has no default. You must explicitly specify the [[HeadingLevel]] of all WHeadings used in an application. For more information see [[specifying the HeadingLevel||HeadingLevel#specifying-the-headinglevel]].

## WComponents which are not headings

Some WComponents contain labeling elements which may appear similar to headings. No WComponent outputs a h2...h6 element other than WHeading. Only those components which output a default heading output a H1 element. The components which are most commonly confused with WHeadings are:

* the summary element of a [[WCollapsible]] (unless the headingLevel property s set);
* the legend of a [[WFieldSet]]; and
* a [[WLabel]] associated with a WComponent which outputs a [[compound form control|WComponent form controls#wcomponents-which-output-complex-form-controls]].

## Margins

WHeading is a [[marginable|Margin]] component. If a [[Margin]] is not defined for a WHeading then the margin is determined by the theme or the client user agent.

## Further information

* [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WHeading.html);
* [SchemaDoc](http://bordertech.github.io/wcomponents/schema/heading_xsd.html);
* [HTML Specification](https://html.spec.whatwg.org/multipage/semantics.html#the-h1,-h2,-h3,-h4,-h5,-and-h6-elements);
* [[List of WComponents]].
