WCollapsible is a component for adding a section of content which is able to be collapsed down to a label.

## HTML output

WCollapsible outputs a [HTML details element](https://html.spec.whatwg.org/multipage/forms.html#the-details-element). The WCollapsible's labelling element outputs a [HTML summary element](https://html.spec.whatwg.org/multipage/forms.html#the-summary-element).

Any WComponent may be added to a WCollapsible.

### Labelling element restrictions

The WCollapsible's labelling element must comply with the following requirements:

* the content must provide an adequate short summary of or caption for the WCollapsible's content;
* the content must include palpable content;
* the content must include content which is available to assistive technologies, for example if the labelling element contains only an image then that image must have an appropriate 'alt' attribute which indicates the intent and purpose of the WCollapsible's labelling element and content;
* the content must contain only phrasing content.

It is recommended that the labelling element should not contain any interactive content as this may lead to usability problems when the interactions with the labelling element which is also the controller for the open state of the WCollapsible may conflict with or be perturbed by the interactions for the added interactive content.

##  Usability Issues with Collapsible Sections

You should refrain from putting form controls into the content of a WCollapsible. All input controls should be perceivable by the user.

## UI-related Properties

### The open property

This property indicates whether a WCollapsible is 'open' on page load. The open state of any WCollapsible has no impact on the open state of other WCollapsibles in the UI.

When specifying a WCollapsible you must indicate the conditions under which it should be open on page load.

### The hidden property

A WCollapsible may be hidden on page load. When hidden the WCollapsible is not available to any compliant user agent. It is present in the source and is not obscured in any way. This property is determined by a WSubordinateControl. When a WCollapsible is hidden all of its content is hidden.

### The HeadingLevel property

The [[HeadingLevel]] property allows the WCollapsibles labelling component to be exposed as a HTML heading element H1-H6. This can improve accessibility for views which contain many WCollapsibles with repeated content. This scenario could be considered a design flaw. This property must be used with caution though as it can lead to the creation of other accessibility problems.

### The mode property

WCollapsible has a `mode` property which indicates how the WCollapsible's content is loaded, including [[Ajax modes]]. This is important in ensuring optimal performance of your applications and the mode should be explicitly specified for every WCollapsible.

#### Available Modes

The following Modes are supported:

* `CLIENT` in which the content is always present on page load and opening the WCollapsible does not involve any interaction with the server;
* `LAZY` in which the content is only present if the WCollapsible is open. The content will be fetched using AJAX if and when the WCollapsible is first opened. Once the WCollapsible has been opened the content is kept for the life of the page;
* `DYNAMIC` in which the content is only present if the WCollapsible is open. The content will be fetched using AJAX if and each time the WCollapsible is opened;
* `EAGER` in which the content is not present on page load. The content will be fetched using AJAX as the page loads and in a separate request. It is loaded into the WCollapsible's content panel as soon as it is available. Once the content is loaded it is kept for the life of the page.

## Grouping WCollapsibles

WCollapsibles may be grouped so that they can be controlled by a [[WCollapsibleToggle]]. This is done by adding each WCollapsible to a WComponentGroup. The important part of this for UI analysts and designers is that if a WCollapsibleToggle is included in your UI you must indicate every WCollapsible included in the group.

### Grouped behaviour for nested WCollapsibles

A WCollapsibleToggle will only act on WCollapsibles explicitly added to its group. If a WCollapsible in a group has WCollapsibles in its content they will not be affected by the [[WCollapsibleToggle]] unless they are also in the same group.

## Related components

* [[WPanel]]
* [[WSection]]
* [[WCollapsbileToggle]]

## Further information

* [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WCollapsible.html);
* [JSDoc](https://bordertech.github.io/wcomponents/jsdoc/module-wc_ui_collapsible.html);
* [SchemaDoc](https://bordertech.github.io/wcomponents/schema/collapsible_xsd.html);
* [HTML Specification](https://html.spec.whatwg.org/multipage/forms.html#the-details-element);
* [[List of WComponents]].
