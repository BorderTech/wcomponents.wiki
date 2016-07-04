WHeading is a component for creating headings.

## HTML output

WHeading outputs an element dependent upon its HeadingLevel property. These are h1, h2, h3, h4, h5 or h6 elements.

Any Wcomponent may be added to a WHeading, though it may be inappropriate to add form controls or similar interactive elements since it is difficult to argue that a control forms part of a heading.

WHeading outputs non-phrasing content and must not be placed in WComponents which must only contain phrasing content.

## The HeadingLevel

The [[HeadingLevel]] is used to indicate the level of the heading within the section hierarchy. This is a required property and has no default. You must explicitly specify the HeadingLevel of all WHeadings used in an application.

### Specifying the HeadingLevel

Headings must be sequential within a piece of sectioning content. For example within any section a WHeading of [[HeadingLevel]].H3 (equivalent to h3) must be within the content scope of a WHeading of HeadingLevel.H2 (h2) and any WHeading subordinate to a WHeading of HeadingLevel.H2 (h2) must be a WHeading of [[HeadingLevel]].H3 (h3).

The sections within a WComponents application are:

* WApplication
* WPanel of type ACTION;
* WPanel of type CHROME;
* WSection; and
* WDialog.

[[WPanel]] of type ACTION, [[WPanel]] of type CHROME, [[WSection]] and [[WDialog]] have a default default heading which is a H1 element and so the top level heading within the component's content should be WHeading of [[HeadingLevel]].H2.

[[WApplication]] must contain a WHeading of [[HeadingLevel]].H1 which is **not** nested within another section. In effect this means that only a [[WPanel]] of `type` `HEADER` should ever contain a WHeading of [[HeadingLevel]].H1 since this is normally the first content container within a [[WApplication]].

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
