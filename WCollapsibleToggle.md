WCollapsibleToggle is a component which outputs a tool used to expand or collapse a group of [[WCollapsibles|WCollapsible]].

<figure>
![Screen shot of WCollapsibleToggle](img/WCollapsibleToggle.png)
<figcaption>A screen shot showing a WCollapsibleToggle</figcaption>
</figure>

## HTML output

WCollapsibleToggle outputs a [HTML ul element](https://html.spec.whatwg.org/multipage/semantics.html#the-ul-element) with two list items: one to expand all and one to collapse all. The ul element has a WAI-ARIA role of `radiogroup`. The items each contain a [HTML button element](https://html.spec.whatwg.org/multipage/forms.html#the-button-element) with a WAI-ARIA role of `radio` since their selection is mutually exclusive.

## Positioning WCollapsibleToggle

A WCollapsibleToggle **should** appear before the controlled [[WCollapsibles|WCollapsible]]. It may be deemed an accessibility failure if a control alters the state of the page ahead of the current cursor point.

## Using WCollapsibleToggle

A WCollapsibleToggle should only be specified when a group of [[WCollapsibles|WCollapsible]] exists on a single screen and it is reasonable for the user to expand (or collapse) them all. You should probably avoid specifying a WCollapsibleToggle if the group consists of only a single [[WCollapsible]] or if it is not desirable or reasonable for the user to expand all [[WCollapsibles|WCollapsible]] at once.

## Related components

* [[WCollapsbile]]

## Further information

* [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WCollapsibleToggle.html);
* [JSDoc](http://bordertech.github.io/wcomponents/jsdoc/module-wc_ui_collapsibleToggle.html);
* [SchemaDoc](http://bordertech.github.io/wcomponents/schema/collapsibleToggle_xsd.html).
