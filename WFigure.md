WFigure is a component for adding a section of content, usually graphical, which is able to be associated with a labelling element.

## HTML output

WFigure outputs a HTML figure element. The WFigure's [[labelling element|WDecoratedLabel]] outputs a HTML figcaption element.

### Labelling element restrictions

The WFigure's [[labelling element|WDecoratedLabel]] must comply with the following requirements:

* the content must provide an adequate caption for the WFigure's content;
* the content must include palpable content;
* the content must include content which is available to assistive technologies, for example if the labelling element contains only an image then that image must have an appropriate 'alt' attribute which indicates the intent and purpose of the WFigure's labelling element and content;
* the content must contain only phrasing content.

## UI Properties

The following are the properties of WFigure which are available for manipulation within an application and which have a UI consequence. A separate section is included for the mode property which has performance and usability implications but no impact on the structure or appearance of the WFigure. A separate section is included for the groupName property which impacts the interaction model but not the structure or appearance of the WFigures in the group.

### The hidden property

A WFigure may be hidden on page load. When hidden the WFigure is not available to any compliant user agent. It is present in the source and is not obscured in any way. This property is determined by a [[WSubordinateControl]]. When a WFigure is hidden all of its content is hidden.

## WFigure modes and performance optimisation

WFigure has a Mode property which indicates how the WFigure's content is loaded. This is important in ensuring optimal performance of your applications and the mode should be explicitly specified for every WFigure.

### Available Modes

The following Modes are supported:

* LAZY in which the content is only present if the WFigure is not hidden. The content will be fetched using AJAX if and when the WFigure is first shown.
* EAGER in which the content is not present on page load. The content will be fetched using AJAX as the page loads and in a separate request. It is loaded into the WFigure's content as soon as it is available. Once the content is loaded it is kept for the life of the page.

For more information about Modes, performance implications, and determining the correct mode to specify see [[Ajax modes]].

## Margins

WFigure is a [[marginable|Margin]] component.

## Further information

* [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WFigure.html);
* [SchemaDoc](https://bordertech.github.io/wcomponents/schema/figure_xsd.html);
* [[List of WComponents]].
