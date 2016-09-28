WToggleButton is a component used to make a single on/off switch control. It can be used as a trigger for a [[WSubordinateControl]] or [[WAjaxControl]].

<!-- TOC depthFrom:2 depthTo:4 withLinks:1 updateOnSave:0 orderedList:0 -->

- [Creating a WToggleButton](#creating-a-wtogglebutton)
- [HTML output](#html-output)
- [Labeling a WToggleButton](#labeling-a-wtogglebutton)
- [Grouping WToggleButtones](#grouping-wtogglebuttones)
	- [When to use a group of WToggleButtones](#when-to-use-a-group-of-wtogglebuttones)
- [UI-related Properties](#ui-related-properties)
	- [Note for Developers](#note-for-developers)
	- [The selected property](#the-selected-property)
	- [The disabled property](#the-disabled-property)
		- [UI designer note](#ui-designer-note)
	- [The hidden property](#the-hidden-property)
	- [The toolTip property](#the-tooltip-property)
	- [The readOnly property](#the-readonly-property)
	- [The mandatory property](#the-mandatory-property)
	- [The buttonId property](#the-buttonid-property)
	- [Default focus](#default-focus)
	- [The htmlClass property](#the-htmlclass-property)
- [Related components](#related-components)
- [Further information](#further-information)

<!-- /TOC -->

## Creating a WToggleButton
WToggleButton is a simple input control and is created by calling one of its constructors. The WToggleButton should contain a text description for accessibility purposes.

``` java
// A simple toggle button to show more information
WToggleButton toggle = new WToggleButton("More information");

// A toggle button which is initially selected
WToggleButton toggleSelected = new WToggleButton("More information", true);
```

## Using WToggleButton
The most usual use-case for WToggleButton is to invoke a [[WAjaxControl]] or [[WSubordinateControl]]. A WToggleButton may also stand in for a WCheckBox and be labelled in the same way either directly or by using [[WField]]. Unlike [[WCheckBox]] though, if the WToggleButton is manually associated with a [[WLabel]] then the [[WLabel]] must be placed in the UI **immediately before** the WToggleButton.

## Labeling a WToggleButton
All WToggleButtones in a UI must be associated with a text description or label or otherwise have their usage and intent exposed to all users. This may be done using (in order of preference):

* a text description on the WToggleButton;
* [[WLabel]] or by using the WToggleButton in a [[WField]] (preferred) this is required if the label must be visible in the
UI; or
* the [[toolTip|WComponents toolTip property]] property if the label does not have to be visible in the UI; or
* the [[accessibleText|WComponents accessibleText property]] property of WToggleButton.

When designing a UI containing a WToggleButton the [[WLabel]] **must** be placed immediately **before** the toggle button:

## HTML output
A WToggleButton will output a [HTML button element](https://html.spec.whatwg.org/multipage/forms.html#the-button-element) in the checkbox state.

When a WToggleButton is in a read-only state the output is a span element decorated to indicate the selected state of the control.

## UI-related Properties
The following are the properties of WToggleButton which are available for manipulation within an application and which have a UI consequence. The following descriptions are, therefore, mostly for the consumption of those who need to specify a UI design. The properties of [[WCheckBox]] apply to WToggleButton with the following exceptions:

* the [[`buttonId` property|WCheckBox#the-buttonid-property]] may not be set as the input is not a submitting control;
* the [[`mandatory` property|WCheckBox#the-mandatory-property]] may not be set as a toggle switch which is mandatory is pointless - if the switch may not be turned off then it is not a switch;
* `submitOnChange` is not supported as
  1. a toggle button is not a submitting control, it is a toggle switch and
  2. `submitOnChange` is being phased out and will not be enabled on any new controls.

### Note for Developers
The default state of most of these properties may be set explicitly using the usual accessor syntax. It would, of course, be more usual to set the state based on underlying data, for example a Bean value rather than setting it explicitly. To take the selected state as an example:
``` java
// Creating a WToggleButton selected by default:
WToggleButton toggle = new WToggleButton(true);

// Setting the selected state of an existing WToggleButton 'toggle':
toggle.setSelected(true);
// Unsetting the selected state of existing WToggleButton 'toggle':
toggle.setSelected(false);
```
To test if a WToggleButton is in a selected state use its accessor:
``` java
// given WToggleButton 'toggle'
if (toggle.isSelected()) {
  // do stuff
}
```
### Text content
A WToggleButton should contain a text label even though this is not visible in the UI. This may be set in the constructor as shown above or by using the text accessors. This text is implemented as a Serializable and may be internationalised. The text should succinctly describe the purpose of the WToggleButton.

``` java
// given WToggleButton toggle and

// to set text
toggle.setText("Show more information");

// to get the current text
String toggleText = toggle.getText();
```

### The selected property
When this property is `true` the toggle button will be selected on load. This property is most usually set based on the state of the control in the underlying data system and should _only_ be specified if the initial state of a WToggleButton is to be `selected` _when presented to a new user for the first time_. This **must**, therefore, be explicitly specified.

### The disabled property
A WToggleButton may be disabled on page load. When disabled the WToggleButton will not respond to user interaction. This property may be used in conjunction with [[WSubordinateControl]] to enable or disable content without making another server call. In this case the state is managed by the [[WSubordinateControl]] and does not have to be set explicitly. The disabled state is ignored if the WToggleButton is also in a readOnly state.

#### UI designer note
A disabled toggle button has no rational checked state: a checked, disabled toggle button is the same as an unchecked disabled toggle button and **both** will be considered unchecked.

### The hidden property
A WToggleButton may be hidden on page load. When hidden the WToggleButton is not available to any compliant user agent. It is present in the source and is not obscured in any way. This property is determined by a [[WSubordinateControl]]. When a WToggleButton is hidden a [[WLabel]] associated with it is also hidden.

### The toolTip property
See [[toolTip|WComponents toolTip property]].

### The readOnly property

The readOnly property changes the output rendering of the WToggleButton so that it appears as a graphical representation of the control in the state set when last updated. The control is not able to be interacted with by the user and does not return any value back to the application.

A WToggleButton in a readOnly state may be the target of a [[WSubordinateControl]] or [[WAjaxControl]]. If it is the target of an AJAX action its state may be changed to remove the readOnly setting.

### Default focus

A WToggleButton in an enabled, interactive state may be set as the default focus point for a page. If this is specified it **must** comply with accessibility principles regarding focus and not put users into a position where they may skip content required for full understanding of the current view.

### The htmlClass property
This property allows one or more values to be added to the component's outer HTML element. This can be used for fine-grain styling of specific components but should be used with care. For more information see [[WComponents HTML class property]].

``` java
WToggleButton toggle = new WToggleButton("Show more");
// to set class attribute values on the HTML output
toggle.setHtmlClass("myMagicClass anotherMagicClass");
```

## Related components
* [[WCheckBox]]
* [[WButton]]
* [[WComponent form controls]]

## Further information
* [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WToggleButton.html);
* [HTML Specification](https://html.spec.whatwg.org/multipage/forms.html#the-button-element);
* [[List of WComponents]].
