WRadioButton is a component used to make a radio button form control. A radio button is a binary selection control which is able to be selected by the user but may only be deselected by selecting another radio button in the same group.

A UI must **never** contain a single interactive, enabled, visible WRadioButton. A group of WRadioButtons must always contain exactly zero or at least two interactive, enabled, visible radio buttons.

<!-- TOC depthFrom:2 depthTo:3 withLinks:1 updateOnSave:0 orderedList:0 -->

- [HTML output](#html-output)
- [Labeling a WRadioButton](#labeling-a-wradiobutton)
- [Grouping WRadioButtons](#grouping-wradiobuttons)
	- [When to use a group of WRadioButtons](#when-to-use-a-group-of-wradiobuttons)
- [Default selection](#default-selection)
- [Specifying end conditions for actions which change the number or state of WRadioButtons in a group](#specifying-end-conditions-for-actions-which-change-the-number-or-state-of-wradiobuttons-in-a-group)
- [UI Properties](#ui-properties)
	- [The selected property](#the-selected-property)
	- [The disabled property](#the-disabled-property)
	- [The hidden property](#the-hidden-property)
	- [The toolTip property](#the-tooltip-property)
	- [The readOnly property](#the-readonly-property)
	- [The required property](#the-required-property)
	- [The buttonId property](#the-buttonid-property)
- [Related components](#related-components)
- [Further information](#further-information)

<!-- /TOC -->

## HTML output

A WRadioButton will output a HTML input element in the radio state.

## Labeling a WRadioButton

All WRadioButtones in a UI must be associated with a label. This may be done using:

  - [[WLabel]] (preferred) this is required if the label must be visible in the UI; or
  - using the [[toolTip|WComponents toolTip property]] property if the label does not have to be visible in the UI.

When designing a UI containing a WRadioButton the label must be placed **immediately after** the radio button.

A WRadioButton which is _not_ appropriately labelled may display an [[unlabelled control warning|unlabelled inputs]].

## Grouping WRadioButtons

A WRadioButton must be placed into a group. In most cases a logical group of radio buttons is best implemented through [[WRadioButtonSelect]].

A Group of WRadioButtons is a single selection tool. It only support zero selections if:

  - no radio buttons in the group are selected on page load; and
  - no radio buttons in the group are selected by the user; and
  - the user does not use an access key to focus a radio button in the group; and
  - the user does not focus a deselected radio button then use the arrow keys to move to a previous or subsequent radio button.

### When to use a group of WRadioButtons

As mentioned above, most logical groups of radio buttons should be implemented using a [[WRadioButtonSelect]] which is a significantly lighter component for this purpose. The following circumstances are when a [[WRadioButtonSelect]] is not appropriate:

  - the radio buttons are not visually grouped within a single section of the UI which can contain a HTML Fieldset element, for example if the radio buttons occupy a column of a [[WTable]] or are dispersed in the UI;
  - the labels of the radio buttons contain content other than plain text and in this case each WRadioButton will have to be associated with a [[WLabel]] as [[WRadioButtonSelect]] allows for only plain text labels.

## Default selection

The interaction model for a group of radio buttons makes it extremely problematic to specify a group of WRadioButtons with no WRadioButton selected by default. Please consult the documentation on implicit null selection for the conditions which a group of WRadioButtons must comply with before it may be specified to have no single WRadioButton selected by default.

## Specifying end conditions for actions which change the number or state of WRadioButtons in a group

A WRadioButton in a screen is deemed to be in an interactive state if and only if:

  - it is not in a read-only state; and
  - it is not in a disabled state; and
  - it is not hidden; and
  - it is not nested in any component which would cause it to be hidden by virtue of that component being hidden or closed (if a [[WTab]] or [[WCollapsible]]); and
  - it is not nested in any component which causes it to be disabled by virtue of that component being disabled and that disabled state flowing onto its content (this latter state will be caused by using a WSubordinateControl disable action).

If your application includes any [[WSubordinateControl]] or [[WAjaxControl]] which target one or more WRadioButtons you must ensure, **and explicitly specify** the following end conditions for **each and every** such action:

1. a group of WRadioButtons must have exactly zero or at least two WRadioButtons which are in an interactive state;
2. if an action disables, hides, makes read-only or removes a WRadioButton in a group then after that action has taken place there must be exactly zero or no fewer than two WRadioButtons in an interactive state still in the group in the current screen;
3. if point number two cannot be complied with because the penultimate active WRadioButton in a group is being removed, hidden, disabled or made read only then either the action must not be made available or both remaining WRadioButtons in the group must undergo the same action resulting in exactly zero WRadioButtons in that group being in an interactive state.

## UI Properties

The following are the properties of WRadioButton which are available for manipulation within an application and which have a UI consequence.

### The selected property

When this property is set `true` the radio button will be checked on page load. Only one WRadioButton in a group may be marked as selected on page load. When a WRadioButton is selected it forms the tab stop for all radio buttons in its group. If you disperse your radio buttons you may cause accessibility issues for keyboard users.

### The disabled property

A WRadioButton may be disabled on page load. When disabled the WRadioButton will not respond to user input or interaction. This property may be used in conjunction with [[WSubordinateControl]] controls to enable or disable content without making another server call. The `disabled` state is ignored if the WRadioButton is also in a `readOnly` state.

#### disabled checkable controls

A disabled form control does not return its value to the application when the form is submitted. If a WRadioButton is disabled via a subordinate control after its state has been updated by the user its state will not be updated. Some user agents may not render the selected state of a disabled radio button.

### The hidden property

A WRadioButton may be hidden on page load. When hidden the WRadioButton is not available to any compliant user agent. It is present in the source and is not obscured in any way. This property is determined by a [[WSubordinateControl]]. When a WRadioButton is hidden a [[WLabel]] associated with it is also hidden.

### The toolTip property

See [[toolTip|WComponents toolTip property]]. This property may be used to create an accessible label equivalent for the component if the application design precludes the presentation of a visible label.

### The readOnly property

The `readOnly` property changes the output rendering of the WRadioButton so that it appears as a graphical representation of the control in the state set when last updated. The control is not able to be interacted with by the user and does not return any value back to the application.

A WRadioButton in a readOnly state may be the target of a [[WSubordinateControl]] or [[WAjaxControl]]. If it is the target of an AJAX action its state may be changed to remove the `readOnly` setting.

### The required property

This property marks a WRadioButton as being a mandatory field in the UI. The [[WLabel]] for the component is not decorated with a visual indicator that the component is mandatory since the label is the answer: your question should be marked as mandatory.

If a WRadioButton is marked as required then its only valid state which will allow completion of a form submission is that one radio button in its group is checked. If one WRadioButton in a group is marked as required then all WRadioButtons in that group should be marked as required.

#### Required field markers

A single WRadioButton does not constitute a form control but only a facet, or option, within the form control defined by the group. When using a [[WRadioButtonSelect]] the component is rendered inside a HTML fieldset element with requisite required indicator at the group level. The only way to adequately provide a required indicator for a group of individual WRadioButtons is to place the group into a [[WFieldSet]]. The [[WFieldSet]] then has its `required` property set which indicates that at least one control within that [[WFieldSet]] must be complete.

Since WRadioButton has accessible required properties intrinsic to the control it may, under very limited circumstances, to provide a graphic marker within the component which provides the 'question' for the WRadioButtons. In most cases this should be a [[WFieldSet]] in which case setting the WFieldSet's required property as described above is all that needs be done. The only other grouping mechanism which provides adequate accessibility is to place the WRadioButtons into cells in a single row or column of a [[WTable]] and to ensure that the row or column header (as appropriate) contains the 'question' and, if preferred, a [[WStyledText]] of Type.MANDATORY_INDICATOR to indicate that exactly one of the radio buttons in the row/column must be selected.

### The buttonId property

A WRadioButton may be associated with a [[WButton]] in a way that if the user hits the `ENTER` key whilst the WRadioButton has focus then the nominated WButton will be deemed to be the control which submits the form to the server. This setting is not used if the WRadioButton is also a [[WAjaxControl]].

## Related components

  - [[WCheckBox]]
  - [[WRadioButtonSelect]]
  - [[WComponent form controls]]

## Further information

  - [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WRadioButton.html);
  - [SchemaDoc](https://bordertech.github.io/wcomponents/schema/radioButton_xsd.html);
  - [HTML Specification](https://html.spec.whatwg.org/multipage/forms.html#the-input-element);
  - [[List of WComponents]].
