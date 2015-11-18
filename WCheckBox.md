WCheckBox is a component used to make a checkbox form control. A CheckBox is a binary selection control which is able to be both selected and deselected by the user independent of any other control in the view.

## HTML output

A WCheckBox will output a [HTML input element](https://html.spec.whatwg.org/multipage/forms.html#the-input-element) in the checkbox state.

If the readOnly property is set `true` then the output will be a [HTML span element](https://html.spec.whatwg.org/multipage/semantics.html#the-span-element) with a decoration to indicate the state of the WCheckBox. This decoration is determined by WAI-ARIA attributes including the next-generation ARIA 1.1 support of `aria-readonly` on the role `checkbox`.

## Labeling a WCheckBox

All WCheckBoxes in a UI must be associated with a label. This may be done using:

* [[WLabel]] or by using the WCheckBox in a [[WField]] (preferred) this is required if the label must be visible in the
UI; or
* using the toolTip property if the label does not have to be visible in the UI.

When designing a UI containing a WCheckBox the label must be placed immediately **after** the checkbox.

## Grouping WCheckBoxes

A WCheckBox may be placed into a group. This group can then be addressed by a [[WSelectToggle]]. A logical group of check boxes should be grouped in this way even if they are not the target of a [[WSelectToggle]]. In most cases a logical group of check boxes is best implemented through [[WCheckBoxSelect]]. If a group of WCheckBoxes must be used then they must be grouped in the UI. The only appropriate grouping components are either a [[WFieldSet]] or a column in a [[WTable]].

A Group of WCheckBoxes is a multi-selection (0...n of n options) tool which supports [[implicit null selection|WComponents null selection]].

### When to use a group of WCheckBoxes

As mentioned above, most logical groups of check boxes should be implemented using a [[WCheckBoxSelect]] which is a significantly lighter component for this purpose. The following circumstances are when a [[WCheckBoxSelect]] is not appropriate:

* The check boxes are not visually grouped within a single section of the UI which can contain a HTML fieldset element. For example if the check boxes occupy a column of a [[WTable]] or are dispersed in the UI.
* The labels of the check boxes contain content other than plain text. In this case each WCheckBox will have to be associated with a [[WLabel]] as [[WCheckBoxSelect]] allows for only plain text labels.

If a group of WCheckBoxes must be used then they must be grouped in the UI. The only appropriate grouping components are either a [[WFieldSet]] or a column in a [[WTable]].


## UI-related Properties

The following are the properties of WCheckBox which are available for manipulation within an application and which have a UI consequence.

### The selected property

When this property is set true the check box will be checked on page load.


### The disabled property

A WCheckBox may be disabled on page load. When disabled the WCheckBox will not respond to user input or interaction. This property may be used in conjunction with [[WSubordinateControl]] to enable or disable content without making another server call. The disabled state is ignored if the WCheckBox is also in a readOnly state.

### The hidden property

A WCheckBox may be hidden on page load. When hidden the WCheckBox is not available to any compliant user agent. It is present in the source and is not obscured in any way. This property is determined by a [[WSubordinateControl]]. When a WCheckBox is hidden a [[WLabel]] associated with it is also hidden.

### The toolTip property

The toolTip property is an optional piece of text which can be used to provide a title attribute to the WCheckBox's output element. This is then exposed in some user agents as a hover-effect "tool tip".

### The readOnly property

The readOnly property changes the output rendering of the WCheckBox so that it appears as a graphical representation of the control in the state set when last updated. The control is not able to be interacted with by the user and does not return any value back to the application.

A WCheckBox in a readOnly state may be the target of a [[WSubordinateControl]] or [[WAjaxControl]]. If it is the target of an AJAX action its state may be changed to remove the readOnly setting.

### The required property

This property marks a WCheckBox as being a mandatory field in the UI. The [[WLabel]] for the component is decorated with a visual indicator that the component is mandatory. The primary UI indicator of a mandatory input is the `required` attribute on the HTML input element.

If a WCheckBox is marked as required then its only valid state which will allow completion of a form submission is that it is checked.

If a WCheckBox is added to a component group then it should not be individually marked as required unless it is always required: not if any one checkbox in the group is required. [[WCheckBoxSelect]] allows a group of check boxes to be marked as required in a way which conforms with WCAG 2.0, WCheckBox does not.

To indicate that a group of WCheckBox components is required (ie at least one WCheckBox must be selected) the group must be placed into a [[WFieldSet]]. The [[WFieldSet]] then has its required property set which indicates that at least one control within that [[WFieldSet]] must be complete.

### The buttonId property

A WCheckBox may be associated with a [[WButton]] in a way that if the user hits the `ENTER` key whilst the WCheckBox has focus then the nominated [[WButton]] will be deemed to be the control which submits the form to the server. This setting is not used if the WCheckBox is also an AJAX controller.

## Related components

* [[WCheckBoxSelect]]
* [[WRadioButton]]
* [[WRadioButtonSelect]]
* [[WComponent form controls]]

## Further information

* [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WCheckBox.html);
* [SchemaDoc](https://bordertech.github.io/wcomponents/schema/checkBox_xsd.html);
* [HTML Specification](https://html.spec.whatwg.org/multipage/forms.html#the-input-element);
* [[List of WComponents]].
