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

Usability Issues with Collapsible Sections

You should refrain from putting form controls into the content of a WCollapsible. All input controls should be perceivable by the user.
