WCheckBox is a component used to make a checkbox form control. A CheckBox is a binary selection control which is able to be both selected and deselected by the user independent of any other control in the view.
<!-- TOC depthFrom:2 depthTo:4 withLinks:1 updateOnSave:0 orderedList:0 -->

- [Creating a WCheckBox](#creating-a-wcheckbox)
- [HTML output](#html-output)
- [Accessibility](#accessibility)
	- [Labeling a WCheckBox](#labeling-a-wcheckbox)
	- [Access Keys](#access-keys)
	- [Grouping WCheckBoxes](#grouping-wcheckboxes)
		- [When to use a group of WCheckBoxes](#when-to-use-a-group-of-wcheckboxes)
- [UI-related Properties](#ui-related-properties)
	- [Note for Developers](#note-for-developers)
	- [The selected property](#the-selected-property)
	- [The disabled property](#the-disabled-property)
		- [UI designer note](#ui-designer-note)
	- [The hidden property](#the-hidden-property)
	- [The toolTip property](#the-tooltip-property)
	- [The readOnly property](#the-readonly-property)
	- [The mandatory property](#the-mandatory-property)
	- [The defaultSubmitButton](#the-defaultsubmitbutton)
	- [Default focus](#default-focus)
	- [The htmlClass property](#the-htmlclass-property)
- [Testing](#testing)
- [Related components](#related-components)
- [Further information](#further-information)

<!-- /TOC -->

## Creating a WCheckBox

WCheckBox is a simple input control and is created by calling one of its constructors. A WCheckBox should normally be associated with a [[WLabel]]. This is usually done using [[WFieldLayout]]'s `addField` methods.

``` java
// A simple checkbox
WCheckBox cb = new WCheckBox();
// ...
// add the checkbox to the UI using WFieldLayout 'layout'
layout.addField("I agree", cb);

// A check box which is initially selected
WCheckBox cbSelected = new WCheckBox(true);
// ...
// add this check box to your UI using WFieldLayout 'layout'
layout.addField("Send me spam", cbSelected);
```

[[WFieldLayout]]'s `addField` methods ensure the label always appears in the correct position relative to the check box.

## HTML output

A WCheckBox will output a [HTML input element](https://html.spec.whatwg.org/multipage/forms.html#the-input-element) in the checkbox state.

![A check box with its label](img/WCheckBox.png)

When a WCheckBox is in a read-only state the output is a span element decorated to indicate the selected state of the control and with appropriate exposure of the state to assistive technologies.

![WCheckBoxes in the read-only state](img/WCheckBox_readonly.png)

## Accessibility

### Labeling a WCheckBox

All WCheckBoxes in a UI must be associated with a label or otherwise have their usage and intent exposed to all users. This may be done using (in order of preference):

  - [[WLabel]] or by using the WCheckBox in a [[WField]] (preferred) this is required if the label must be visible in the
UI; or
  - using the [[toolTip|WComponents toolTip property]] property if the label does not have to be visible in the UI; or
  - using the [[accessibleText|WComponents accessibleText property]] property of WCheckBox.

When designing a UI containing a WCheckBox the [[WLabel]] **must** be placed immediately **after** the checkbox:

![A selected check box with its label](img/WCheckBox_checked.png)

A WCheckBox which is _not_ appropriately labelled may display an [[unlabelled control warning|unlabelled inputs]].

### Access Keys

A [[WLabel]] for a WCheckBox may be given an [[access key|Using access keys]] to provide rapid keyboard access.

### Grouping WCheckBoxes

A WCheckBox may be placed into a group. A Group of WCheckBoxes is a multi-selection (0...n of n options) tool which supports [[implicit null selection|WComponents null selection]]. Check boxes would be grouped because:

1. The check boxes form a set of non-mutually-exclusive responses to a given "question";
 and (optionally)
2. The check boxes may be controlled by [[another component|WSelectToggle]] to select and deselect all of them in a single action.

If a set of check boxes are grouped then the appropriate grouping mechanisms are:

1. a [[fieldset|WFieldSet]]; or
2. a headed row or column of a [[table|WTable]]; or
3. as the **only** content following a [[heading|WHeading]].

A logical group of check boxes should be grouped even if they are not the target of a [[WSelectToggle]]. In most cases a logical group of check boxes is best implemented through [[WCheckBoxSelect]].

#### When to use a group of WCheckBoxes

Logical groups of check boxes should be usually implemented using a [[WCheckBoxSelect]] which is a significantly lighter component for this purpose. The following circumstances are when a [[WCheckBoxSelect]] is not appropriate:

  - The check boxes are not visually grouped within a single section of the UI which can contain a HTML fieldset element. For example if the check boxes occupy a column of a [[WTable]] or are dispersed in the UI (though this last case is problematic for usability and accessibility).
  - The labels of the check boxes contain content other than plain text. In this case each WCheckBox will have to be associated with a [[WLabel]] as [[WCheckBoxSelect]] allows for only plain text labels of each option.

If a group of WCheckBoxes must be used then they must be grouped in the UI as described above.

## UI-related Properties

The following are the properties of WCheckBox which are available for manipulation within an application and which have a UI consequence. The following descriptions are, therefore, mostly for the consumption of those who need to specify a UI design.

### Note for Developers

The default state of most of these properties may be set explicitly using the usual accessor syntax. It would, of course, be more usual to set the state based on underlying data, for example a Bean value rather than setting it explicitly. To take the selected state as an example:

``` java
// Creating a WCheckBox selected by default:
WCheckBox cbSelected = new WCheckBox(true);

// Setting the selected state of an existing WCheckBox 'cb':
cb.setSelected(true);
// Unsetting the selected state of existing WCheckBox 'cb':
cb.setSelected(false);
```
To test if a WCheckBox is in a selected state use its accessor:
``` java
// given WCheckBox 'cb'
if (cb.isSelected()) {
  // do stuff
}
```

### The selected property

When this property is `true` the check box will be checked on load. This property is most usually set based on the state of the control in the underlying data system and should _only_ be specified if the initial state of a WCheckBox is to be `selected` _when presented to a new user for the first time_. This **must**, therefore, be explicitly specified.

![A selected check box with its label](img/WCheckBox_checked.png)

### The disabled property

A WCheckBox may be disabled on page load. When disabled the WCheckBox will not respond to user input or interaction. This property may be used in conjunction with [[WSubordinateControl]] to enable or disable content without making another server call. In this case the state is managed by the [[WSubordinateControl]] and does not have to be set explicitly. The disabled state is ignored if the WCheckBox is also in a readOnly state.

![WCheckBox in the disabled state](img/WCheckBox_disabled.png)

#### UI designer note

A disabled check box has no rational checked state: a checked, disabled check box is the same as an unchecked disabled check box and **both** will be considered unchecked.

### The hidden property

A WCheckBox may be hidden on page load. When hidden the WCheckBox is not available to any compliant user agent. It is present in the source and is not obscured in any way. This property is determined by a [[WSubordinateControl]]. When a WCheckBox is hidden a [[WLabel]] associated with it is also hidden.

### The toolTip property

See [[toolTip|WComponents toolTip property]]. A WCheckBox may use the toolTip property if it is not possible to include a label in the UI. This should be a last resort.

### The readOnly property

The readOnly property changes the output rendering of the WCheckBox so that it appears as a graphical representation of the control in the state set when last updated. The control is not able to be interacted with by the user and does not return any value back to the application.

A WCheckBox in a readOnly state may be the target of a [[WSubordinateControl]] or [[WAjaxControl]]. If it is the target of an AJAX action its state may be changed to remove the readOnly setting.

![WCheckBoxes in the read-only state](img/WCheckBox_readonly.png)

### The mandatory property

This property marks a WCheckBox as being a mandatory field in the UI. The [[WLabel]] for the component is decorated with a visual indicator that the component is mandatory. The primary UI indicator of a mandatory input is the `required` attribute on the HTML input element.

![WCheckBoxes in the mandatory state](img/WCheckBox_mandatory.png)

If a WCheckBox is marked as required then its only valid state which will allow completion of a form submission is that it is checked. If a WCheckBox is added to a component group then it should not be individually marked as required unless it is **always** required: **not** if any one checkbox in the group is required. [[WCheckBoxSelect]] allows a group of check boxes to be marked as required in a way which conforms with WCAG 2.0, WCheckBox does not.

To indicate that a group of WCheckBox components is required (ie at least one WCheckBox must be selected) the group must be placed into a [[WFieldSet]]. The [[WFieldSet]] then has its required property set which indicates that at least one control within that [[WFieldSet]] must be complete.

### The defaultSubmitButton

A WCheckBox may be associated with a [[WButton]] in a way that if the user hits the `ENTER` key whilst the WCheckBox has focus then the nominated [[WButton]] will be deemed to be the control which submits the form to the server. This is discussed in more detail in [[Implicit form submission]].

This setting is not used if the WCheckBox is in a [`readOnly` state](#the-readonly-property) or is also an [[AJAX controller|WAjaxControl]].

### Default focus

A WCheckBox in an enabled, interactive state may be set as the default focus point for a page. If this is specified it **must** comply with accessibility principles regarding focus and not put users into a position where they may skip content required for full understanding of the current view.

### The htmlClass property

This property allows one or more values to be added to the component's input element (or wrapper element if in a read-only state). This can be used for fine-grain styling of specific components but should be used with care. For more information see [[WComponents HTML class property]].

``` java
WCheckBox cb = new WCheckBox();
// to set class attribute values on the HTML output
cb.setHtmlClass("myMagicClass anotherMagicClass");
```

## Testing

Prior to WComponents v1.4 WCheckBox could be tested as a regular HTML element using a simple `org.openqa.selenium.WebElement` or a [[SeleniumWComponentWebElement]]. From v1.4 it is recommended that WCheckBox be tested using the `com.github.bordertech.wcomponents.test.selenium.element.SeleniumWCheckBoxWebElement` extension of `WebElement`.

The best way to get a WCheckBox from a test view is by using [[SeleniumWComponentsWebDriver]] which has a method `findWCheckBox(By)`. This can be used in conjunction with `com.github.bordertech.wcomponents.test.selenium.ByLabel`, for example, to find a WCheckBox using its label's text.

``` java
@Test
public void testFindByLabel() {
  SeleniumWComponentsWebDriver driver = getDriver();
  String labelText = "Pick me!";
  SeleniumWCheckBoxWebElement checkBox = driver.findWCheckBox(new ByLabel(labelText, false));
  Assert.assertNotNull("Unable to find checkbox by label text", checkBox);
}
```

The `SeleniumWCheckBoxWebElement` extension provides:

  - `boolean isEnabled()`;
  - `String getValue()`;
  - `boolean isChecked()`;
  - methods provided by [[SeleniumWComponentInputWebElement]]; and
  - methods provided by [[SeleniumWComponentWebElement]].

## Related components

  - [[WCheckBoxSelect]]
  - [[WRadioButton]]
  - [[WToggleButton]]
  - [[WComponent form controls]]

## Further information

  - [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WCheckBox.html);
  - [HTML Specification](https://html.spec.whatwg.org/multipage/forms.html#the-input-element);
  - [[List of WComponents]].
