WLabel is a component used for adding labels to [[WComponents which output form controls|WComponent form controls]]. It is notionally possible to associate a WLabel with any WComponent but not all components produce labellable elements, therefore WLabel will output the correct HTML element dependent upon the component being labeled.

<!-- TOC depthFrom:2 depthTo:3 withLinks:1 updateOnSave:0 orderedList:0 -->

- [Creating WLabel](#creating-wlabel)
- [HTML output](#html-output)
	- [Examples](#examples)
- [Positioning labels](#positioning-labels)
- [Label content](#label-content)
	- [Nesting WComponents](#nesting-wcomponents)
	- [Writing a label](#writing-a-label)
- [UI Properties](#ui-properties)
	- [The hidden property](#the-hidden-property)
	- [The hint property](#the-hint-property)
	- [The toolTip property](#the-tooltip-property)
	- [The accessKey property](#the-accesskey-property)
- [Mandatory field indicators](#mandatory-field-indicators)
- [Long labels](#long-labels)
	- [Positioning a label above a form control](#positioning-a-label-above-a-form-control)
	- [Placing a long label beside a control](#placing-a-long-label-beside-a-control)
	- [Using the label hint](#using-the-label-hint)
- [Related components](#related-components)
- [Further information](#further-information)

<!-- /TOC -->

## Creating WLabel

WLabel may be instantiated directly by calling a constructor or implicitly through `[[WFieldLayout]].addField(String, WComponent)`.

```java
// create a WLabel with text content
WLabel label = new WLabel("Name");

// Create a WLabel 'for' another component
WTextField txtNameField = new WTextField();
WLabel lblNameField = new WLabel("Name", txtNameField);

// Create a WLabel implicitly through WFieldLayout.addField
// Given WFieldLayout layout...
layout.addField("Name", new WTextField());
// or with an input component 'input'
layout.addField("Name", input);

// To get the WLabel from a WField when it has been created implicitly
//Given WField field
WLabel label = field.getLabel();
```

## HTML output

The HTML output of WLabel is dependent upon the WComponent being labeled and us shown in the table below. In all cases the element has a content model of phrasing-content and therefore must not contain any [[Components which output non-phrasing content|WComponent content models#flow-content-which-is-not-phrasing-content]].

WComponent                                       | HTML output                                                                                  | Notes
------------------------------------------------ | -------------------------------------------------------------------------------------------- | -----------------------------------------------------------------------------------------------------------
Any WComponent in a specified read-only mode     | span                                                                                         | This element will have no label-like behaviour.
[[WButton]], [[WConfirmButton                    | WButton]], [[WCancelButton                                                                   | WButton]], [[WPrintButton]]                                                                                 | span | These components should not be associated with a WLabel.
WComponents which output [[labelable elements    | WComponent form controls#wcomponents-which-output-labelable-elements]] which are not buttons | label                                                                                                       |
WComponents which output [[complex form controls | WComponent form controls#wcomponents-which-output-complex-form-controls]]                    | legend and span                                                                                             | The legend is moved out of the viewport and a span element is created as a label emulator to look and behave like a label. The WLabel id is associated with the span.
Other WComponents                                | span                                                                                         | This element will have no label-like behaviour and these components should not be associated with a WLabel.

The actual rendering may depend upon the context of the label. A WLabel for a WComponent which outputs a complex form control will take on the appearance of a legend unless the WLabel is a child of a [[WField]]. In this case it will be a HTML span element but look and behave like a label and a HTML legend element will be output out-of-viewport but within the component's wrapper.

### Examples

- A sample WLabel 'for' a [[WTextField]]:<br>
  ![A label next to a text input](img/wlabel_input.png)
- A sample WLabel 'for' a [[WCheckBoxSelect]]:<br>
  ![A label next to a group of check boxes](img/wlabel_legend.png)<br>
  In this example the check boxes are in a fieldset and the WLabel generates the fieldset legend which is rendered outside of the viewport. The visible 'label' is set as aria-hidden so that AT do not read the content twice as the real labelling component is the legend.
- A sample label 'for' a [[WCheckBox]]:<br>
  ![A label next to a checkbox](img/wlabel_checkbox.png)<br>
  When a WLabel is 'for' a [[WCheckBox]] or [[WRadioButton]] it **must** immediately follow the labelled control. When using `WFieldLayout.addField` to add label/input pairs WComponents will ensure each type of form control has its label in the correct place.
- A sample showing a hidden WLabel:<br>
  ![A label next to a text input followed by a hidden label next to a different text input](img/wlabel_hidden.png)<br>
  In this example the second [[WTextField]] is associated with a WLabel which is hidden.

## Positioning labels

If a WLabel is for a WComponent which outputs a [[labelable element|WComponent form controls#wcomponents-which-output-labelable-elements]] (other than a button component) then its position **must** be:

- if the WLabel is for a [[WCheckBox]] or [[WRadioButton]] then the WLabel must immediately follow the labelled WComponent;
- in all other cases the WLabel must closely precede the labelled WComponent with no intermediate perceptible content.

WComponents which output [[complex form controls|WComponent form controls]] should be associated with a WLabel but if these form controls are _not_ in a [[WFieldLayout]] then the WLabel's output may simply be sitting around the UI looking silly (the WLabel transforms to a span and for a11y purposes the WLabel's content is also output in an out-of-viewport legend element). In this case it is probably (though not always) best to:

- ensure the WLabel is placed immediately before the component being labelled; and/or
- set the WLabel's hidden property to true, though if the WLabel is hidden then the purpose of the labelled component **must** be obvious by context.

Using [[WFieldLayout]] and [[WField]] to add label:component pairs to a UI will ensure all of these requirements are met and that the appearance of label:component pairs is consistent across the various categories of elements output from the WComponents. The best way to ensure consistent layout a label relative to its labelled component is to use the layout property of [[WFieldLayout]].

If a label has particularly long content (rewrite it) then it may be more difficult to place. Some techniques for addressing this are described [below](#long-label).

## Label content

The content of a WLabel must be palpable and accessible to all users. It is **strongly** recommended that the content of a WLabel is a string. A WLabel _may_ contain non-text content so long as that content has a text equivalent which adequately labels the corresponding form control. For example a label for a credit card select [[WRadioButton]] _may_ contain an image corresponding to the branding of the credit card but that [[WImage]] must have alt text which indicates the type of credit card option being represented.

### Nesting WComponents

WLabel may contain any other component which outputs [[phrasing content|WComponent content models#phrasing-content]] except another WLabel and with a limit of no more than one [[labellable element|WComponent form controls#wcomponents-which-output-labelable-elements]] **and** no button controls.

It is **strongly recommended** that WLabel does not contain any [[form components|WComponent form controls]], however a WLabel _may_ contain exactly one [[simple form control|WComponent form controls#wcomponents-which-output-labelable-elements]] (except button controls) but the WLabel **must** be for that form component.

Recommended content for WLabel:

- Text;
- [[WImage]];
- [[WStyledText]] with no `white-space` setting;
- [[WAbbrText]];
- [[WDecoratedLabel]] with [[only phrasing content|WComponent content models#phrasing-content]];
- [[WContainer]] containing any combination of the above.

### Writing a label

Labels should be succint. They **must** provide enough information to indicate the purpose of the labelled control but _should not_ be convoluted. See [below](#long-labels) for more information about long label content.

## UI Properties

The following are the properties of WLabel which are available for manipulation within an application and which have a UI consequence.

### The hidden property

A WLabel may be hidden on page load. When hidden the WLabel is moved out of the viewport but is still available to assistive technologies, this could be used for multiple text fields in an address block for example. This differs from the hidden state of other WComponents which hides the component from all conforming user agents. In addition, if the component labeled by the WLabel is hidden then the WLabel will also be hidden. In this case the WLabel will be hidden from all conforming user agents including assistive technologies. Showing a component using [[WSubordinateControl]] will also show its label, which may be rendered outside of the viewport depending upon the WLabel's own hidden setting.

A hidden WLabel is present in the source and is not obscured in any way. When a WLabel is hidden all of its content is hidden.

**NOTE:** In some cases it may be more appropriate to use the labelled component's [[toolTip|WComponents toolTip property]] property rather than creating a hidden WLabel.

### The hint property

A `hint` is an optional text property of WLabel which can be used to provide extra content to the label which is output as a part of the label but in a different style. It is used to provide extra contextual information to a label.

#### Input constraints

It is strongly recommended that where an input component has constraints (such as a maximum date on a [[WDateField]]) then the constraint should be included in the `hint` of the component's associated WLabel.

### The toolTip property

See [[toolTip|WComponents toolTip property]]. This information may not be available to keyboard-only users who do not use display assistive technologies and therefore should not contain information vital to the purpose of the label.

**It is strongly recommended that this property is never used on a WLabel.**

### The accessKey property

The `accessKey` property is used to set an access key to the target component of the WLabel (where possible). The `accessKey` property is ignored if:

- the target component is in a read-only state; or
- the target component cannot have an access key applied to it.

See [[Using Access Keys]] for more information.

## Mandatory field indicators

Mandatory fields are indicated in WComponents in the following way:

1. if the HTML element output by the component supports the supports the `required` attribute then that attribute is applied to the mandatory component; otherwise the component itself is marked as mandatory by having the WAI-ARIA state `aria-required="true"`; and
2. the label for a mandatory field is styled to have a required marker.

This mechanism does not have to include extra information for users of assistive technologies due to the `required`/`aria-required` setting described above. The label indicator is a _secondary_ indicator of the mandatory state of the control.

The indication that a field is mandatory is a facet of the WComponent which outputs the field, not upon the WLabel for the WComponent.

## Long labels

Despite best efforts at copy writing sometimes a form control will have an excessively long label. Long label text is an accessibility problem but not one which WComponents is able to address since it comes down to data. The only accessible way to use a long label is to rewrite it as a short label. Given that we will occasionally have to design a UI with one or more excessively long form control labels we have a few options for dealing with them.

### Positioning a label above a form control

This is probably the best way to deal with a long label as it allows the label to flow across the available space and therefore occupy fewer vertical lines. This must be weighed against the reduced readability of excessive line length though, so you must be aware of the total line length when the label is presented.

To position a label above a control the label:control pair are added to a [[WFieldLayout]] with its `layout` property set to `STACKED`.

The default arrangement for a `STACKED` [[WFieldLayout]] is to place the controls inline with the left edge of the labels. This may cause issues with UI consistency if the rest of the form controls are in a `FLAT` [[WFieldLayout]]. To address this a `STACKED` [[WFieldLayout]] may have its `labelWidth` property set to the same value as surrounding `FLAT` [[WFieldLayout]](s) and this will result in the controls being indented to the same degree. **NOTE:** setting the `labelWidth` property does not affect the width available to the label in a `STACKED` layout.

### Placing a long label beside a control

In some cases the absolute line length of a label above a control may be so long as to outweigh the readability advantages over a multi-line wrapped block. In these cases it may be better to place the label alongside the control (if other label:control pairs are so arranged).

### Using the label hint

WLabel has a `hint` property which can be used to add extended information to a label. This is then displayed as part of the label in a different style from the core part of the label. This allows the core information needed in the label to stand out and allows the user to concentrate on that.

The label hint will not reduce the word length of the label and may even result in the label occupying more vertical space. It does not help address most accessibility issues surrounding long labels. It does help improve the usability of a long label, to a small extent, by splitting the label into a core part and additional information. This split is stylistic and not semantic, the hint is still part of the label and carries no structural information or extended accessibility helpers.

## Related components

- [[WComponent form controls]]
- [[Labelable WComponents|WComponent form controls#wcomponents-which-output-labelable-elements]]
- [[WDecoratedLabel]] is used as a labelling component of some containers and non-labellable interactive controls;.

## Further information

- [[Unlabelled inputs]];
- [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WLabel.html);
- [HTML Specification](https://html.spec.whatwg.org/multipage/forms.html#the-label-element);
- [[List of WComponents]].
