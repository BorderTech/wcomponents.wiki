WCollapsibleToggle is a component which outputs a tool used to expand or collapse a [[group|CollapsibleGroup]] of [[WCollapsibles|WCollapsible]] or [[accordions|WTabSet]].
<!-- TOC depthFrom:2 depthTo:4 withLinks:1 updateOnSave:0 orderedList:0 -->

- [Creating a WCollapsibleToggle](#creating-a-wcollapsibletoggle)
- [Accessibility](#accessibility)
	- [Positioning WCollapsibleToggle](#positioning-wcollapsibletoggle)
	- [Keyboard driving](#keyboard-driving)
- [Using WCollapsibleToggle](#using-wcollapsibletoggle)
	- [Associating with a CollapsibleGroup](#associating-with-a-collapsiblegroup)
	- [Reporting state](#reporting-state)
- [HTML output](#html-output)
	- [Screenshot](#screenshot)
- [Related components](#related-components)
- [Further information](#further-information)

<!-- /TOC -->
## Creating a WCollapsibleToggle
WCollapsibleToggle has two constructors. The default constructor and one which takes a [[CollapsibleGroup]] as an argument.

```java
WCollapsibleToggle toggle = new WCollapsibleToggle();
// toggle will have to be associated with a group at some point.

//...
// alternatively
// give CollapsibleGroup group.
WCollapsibleToggle toggle = new WCollapsibleToggle(group);
// toggle is now the controller of group.
```

## Accessibility
### Positioning WCollapsibleToggle
A WCollapsibleToggle **should** appear before the controlled [[WCollapsibles|WCollapsible]] and/or [[accordions|WTabSet]]. It may be deemed an accessibility failure if a control alters the state of the page ahead of the current cursor point.

### Keyboard driving
The individual controls output by WCollapsibleToggle are exposed as a pair of radio buttons. The pair constitute a single tab-stop. If either control is in a selected state then that control will receive focus, otherwise the first button will receive focus. The `ARROW` keys are used to move between the two controls and the selected state is set on navigation. The effect of this is that any navigation between the controls will result in the controlled components having their collapsed state toggled.

## Using WCollapsibleToggle
A WCollapsibleToggle should _only_ be specified when a group of [[WCollapsibles|WCollapsible]] and/or [[accordions|WTabSet]] exists on a single screen and it is reasonable for the user to expand (or collapse) them all at once. You should probably avoid specifying a WCollapsibleToggle if the group consists of only a single [[WCollapsible]] or [[accordion|WTabSet]] or if it is not desirable or reasonable for the user to expand all [[WCollapsibles|WCollapsible]] at once.

### Associating with a CollapsibleGroup
A WCollapsibleToggle may be associated with a [[CollapsibleGroup]]. If this is the case only collapsible components in the controlled CollapsibleGroup will be toggled by the WCollapsibleToggle.

If a WCollapsibleToggle is not associated with a [[CollapsibleGroup]] then it will toggle all [[WCollapsible]]s in the current view but will not have any effect on [[accordions|WTabSet]] in the view.

``` java
// A WCollapsibleToggle can be associated with a
// CollapsibleGroup during construction
WCollapsibleToggle toggle = new WCollapsibleToggle(group);

// alternately a group can be associated with a WCollapsibleToggle
toggle.setGroup(group);

// or the other way around
group.setCollapsibleToggle(toggle);
```

### Reporting state
The effect of the WCollapsibleToggle is purely client-side. The individual collapsible components may have [[Ajax modes]] which may result in getting content from the server on expand but the WCollapsibleToggle itself does not report its state during a toggle action.

## HTML output
WCollapsibleToggle outputs a [HTML ul element](https://html.spec.whatwg.org/multipage/semantics.html#the-ul-element) with two list items: one to expand all and one to collapse all. The ul element has a WAI-ARIA role of `radiogroup`. The items each contain a [HTML button element](https://html.spec.whatwg.org/multipage/forms.html#the-button-element) with a WAI-ARIA role of `radio` since their selection is mutually exclusive.

### Screenshot
![Screen shot of WCollapsibleToggle](img/WCollapsibleToggle.png)

## Related components
* [[WCollapsible]]
* [[CollapsibleGroup]]
* [[WTabSet]]

## Further information
* [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WCollapsibleToggle.html);
* [SchemaDoc](http://bordertech.github.io/wcomponents/schema/collapsibleToggle_xsd.html);
* [[List of WComponents]].
