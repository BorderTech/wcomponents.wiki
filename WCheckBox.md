WCheckBox is a component used to make a checkbox form control. A CheckBox is a binary selection control which is able to be both selected and deselected by the user independent of any other control in the view.

<!-- TOC depthFrom:2 depthTo:4 withLinks:1 updateOnSave:0 orderedList:0 -->

- [Creating a WCheckBox](#creating-a-wcheckbox)
- [Accessibility](#accessibility)
  - [Labeling a WCheckBox](#labeling-a-wcheckbox)
  - [Setting a toolTip](#setting-a-tooltip)
  - [Additional labelling text](#additional-labelling-text)
  - [Access Keys](#access-keys)
- [HTML output](#html-output)
- [Read-only](#read-only)
- [Mandatory selection](#mandatory-selection)
- [Selected state](#selected-state)
- [Change action](#change-action)
- [Grouping WCheckBoxes](#grouping-wcheckboxes)
  - [When to use a group of WCheckBoxes](#when-to-use-a-group-of-wcheckboxes)
- [Disabling](#disabling)
  - [UI designer note](#ui-designer-note)
- [Hiding](#hiding)
- [Default submit button](#default-submit-button)
- [Default focus](#default-focus)
- [Testing](#testing)
  - [Related Selenium components](#related-selenium-components)
- [Custom design and behaviour](#custom-design-and-behaviour)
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

[[WFieldLayout]]'s `addField` methods ensure the label always appears in the
correct position relative to the check box.

## Accessibility

### Labeling a WCheckBox

All WCheckBoxes in a UI must be associated with a label or otherwise have their
usage and intent exposed to all users. This may be done using (in order of
preference):

- [[WLabel]] or by using the WCheckBox in a [[WField]] (preferred) this is
  required if the label must be visible in the UI; or
- using the [[toolTip|WComponents toolTip property]] property if the label does
  not have to be visible in the UI; or
- using the [[accessibleText|WComponents accessibleText property]] property of
  WCheckBox.

When designing a UI containing a WCheckBox the [[WLabel]] **must** be placed
immediately **after** the checkbox:

![A selected check box with its label](img/WCheckBox_checked.png)

A WCheckBox which is _not_ appropriately labelled may display an [[unlabelled
control warning|unlabelled inputs]].

### Setting a toolTip

See [[toolTip|WComponents toolTip property]]. A WCheckBox may use the toolTip
property if it is not possible to include a label in the UI. This should be a
last resort.

```java
// with WCheckBox cb
cb.setToolTip("Some further context to this selection.");
```

### Additional labelling text

WCheckBox may have [[accessible text|WComponents accessibleText property]]
applied as information additional to the visible label text. This
should be used with care and restraint as it may result in less accessible
applications.

```java
// with WCheckBox cb
cb.setAccessibleText("Some further context to this selection.");
```

### Access Keys

A [[WLabel]] for a WCheckBox may be given an [[access key|Using access keys]] to
provide rapid keyboard access.

## HTML output

A WCheckBox will output a [HTML input element](https://html.spec.whatwg.org/multipage/forms.html#the-input-element)
in the checkbox state wrapped in a HTML `span` element.

![A check box with its label](img/WCheckBox.png)

When a WCheckBox is in a [read-only state](#read-only) the output is a span
element decorated to indicate the selected state of the control and with
appropriate exposure of the state to assistive technologies.

![WCheckBoxes in the read-only state](img/WCheckBox_readonly.png)

## Read-only

WCheckBox appears as a graphical representation of the control when in a
read-only state. This representation will be of the state set when last updated.
The control is not able to be interacted with by the user and does not return
any value back to the application.

A WCheckBox in a readOnly state may be the target of a [[WSubordinateControl]]
or [[WAjaxControl]]. If it is the target of an AJAX action its state may be
changed to remove the readOnly setting.

![WCheckBoxes in the read-only state](img/WCheckBox_readonly.png)

## Mandatory selection

A WCheckBox may be a mandatory field in the UI, though this is considered
harmful: a mandatory single checkbox is not a selection at all, merely a
confirmation and almost all confirmations are pointless. The [[WLabel]] for the
component is decorated with a visual indicator that the component is mandatory.
The primary UI indicator of a mandatory input is the `required` attribute on the
HTML input element.

![WCheckBoxes in the mandatory state](img/WCheckBox_mandatory.png)

If a WCheckBox is marked as mandatory then its only valid state which will allow
completion of a form submission is that it is checked. If a WCheckBox is added
to a component group then it should not be individually marked as required
unless it is **always** required: **not** if any one checkbox in the group is
required. [[WCheckBoxSelect]] allows a group of check boxes to be marked as
required in a way which conforms with WCAG 2.0, WCheckBox does not.

To indicate that at least one of a group of WCheckBox components is required all
of the WCheckBoxes must be placed into a single [[WFieldSet]]. The [[WFieldSet]]
 may then be set as mandatory. This indicates that at least one control within
that [[WFieldSet]] must be complete.

## Selected state

The selected state of a WCheckBox may be set programatically. This state is most
usually set based on the state of the control in the underlying data system and
should _only_ be specified if the initial state of a WCheckBox is to be
`selected` _when presented to a new user for the first time_. This **must**,
therefore, be explicitly specified.

![A selected check box with its label](img/WCheckBox_checked.png)

``` java
// Creating a WCheckBox selected by default:
WCheckBox cbSelected = new WCheckBox(true);

// Setting the selected state of an existing WCheckBox 'cb':
cb.setSelected(true);
// Unsetting the selected state of existing WCheckBox 'cb':
cb.setSelected(false);
```

The selected state of a WCheckBox may be interrogated to undertake conditional
actions.

``` java
// given WCheckBox 'cb'
if (cb.isSelected()) {
  // do stuff
}
```

## Change action

A WCheckBox may be used to trigger an [[Action]] which runs if the field's
[selected state](#selected-state) changes.

``` java
// with WCheckBox `field`
field.setActionOnChange(new Action() {
  @Override
  public void execute(final ActionEvent event) {
    // do something
  }
});
```

## Grouping WCheckBoxes

A WCheckBox may be placed into a group. A Group of WCheckBoxes is a
multi-selection (0...n of n options) tool which supports [[implicit null
selection|WComponents null selection]]. Check boxes would be grouped because:

1. The check boxes form a set of non-mutually-exclusive responses to a given
   "question"; and (optionally)
2. The check boxes may be controlled by [[another component|WSelectToggle]] to
   select and deselect all of them in a single action in which case they should
   be added to a WComponentGroup.

If a set of check boxes are grouped then the appropriate grouping mechanisms
are:

1. a [[fieldset|WFieldSet]]; or
2. a headed row or column of a [[table|WTable]]; or
3. as the **only** content following a [[heading|WHeading]].

A logical group of check boxes should be grouped even if they are not the target
of a [[WSelectToggle]]. In most cases a logical group of check boxes is best
implemented through [[WCheckBoxSelect]].

To add a WCheckBox to a group for targeting by a [[WSelectToggle]]:

```java
// a WComponentGroup
WComponentGroup<WCheckBox> group = new WComponentGroup<>();
// WCheckBox cb
cb.setGroup(group);
// ... add more WCheckBoxes to the group

// WSelectToggle to target group
WSelectToggle toggle = new WSelectToggle(group);
```

### When to use a group of WCheckBoxes

Logical groups of check boxes should be usually implemented using a
[[WCheckBoxSelect]] which is a significantly lighter component for this purpose.
The following circumstances are when a [[WCheckBoxSelect]] is not appropriate:

- The check boxes are not visually grouped within a single section of the UI
which can contain a HTML fieldset element. For example if the check boxes occupy
a column of a [[WTable]] or are dispersed in the UI (though this last case is
	problematic for usability and accessibility).
- The labels of the check boxes contain content other than plain text. In this
case each WCheckBox will have to be associated with a [[WLabel]] as
[[WCheckBoxSelect]] allows for only plain text labels of each option.

If a group of WCheckBoxes must be used then they must be grouped in the UI as
described [above](#grouping-wcheckboxes).

## Disabling

A WCheckBox may be disabled on page load. When disabled the WCheckBox will not
respond to user input or interaction. This property may be used in conjunction
with [[WSubordinateControl]] to enable or disable content without making another
server call. In this case the state is managed by the [[WSubordinateControl]]
and does not have to be set explicitly. The disabled state is ignored if the
WCheckBox is also in a [read-only](#read-only) state.

![WCheckBox in the disabled state](img/WCheckBox_disabled.png)

### UI designer note

A disabled check box has no rational checked state: a checked, disabled check
box is the same as an unchecked disabled check box and **both** will be
considered unchecked.

## Hiding

A WCheckBox may be hidden on page load. When hidden the WCheckBox is not
available to any compliant user agent. It is present in the source and is not
obscured in any way. This property is determined by a [[WSubordinateControl]].
When a WCheckBox is hidden a [[WLabel]] associated with it is also hidden.

## Default submit button

A WCheckBox may be associated with a [[WButton]] in a way that if the user hits
the `ENTER` key whilst the WCheckBox has focus then the nominated [[WButton]]
will be deemed to be the control which submits the form to the server. This is
discussed in more detail in [[Implicit form submission]].

```java
// given WCheckBox cb and WButton button
// set as button as the default submit button
cb.setDefaultSubmitButton(button);
```

This setting is not used if the WCheckBox is in a [read-only state](#read-only)
or is a trigger for a [[WAjaxControl]].

## Default focus

A WCheckBox in an enabled, interactive state may be set as the default focus
point for a page. If this is specified it **must** comply with accessibility
principles regarding focus and not put users into a position where they may skip
content required for full understanding of the current view. See [[Setting
focus]] for more information.

```java
// given WCheckBox cb
// set as default focus point
cb.setFocussed();
```

## Testing

Prior to WComponents v1.4 WCheckBox could be tested as a regular HTML element
using a simple `org.openqa.selenium.WebElement` or a
[[SeleniumWComponentWebElement]]. From v1.4 it is recommended that WCheckBox be
tested using the
`com.github.bordertech.wcomponents.test.selenium.element.SeleniumWCheckBoxWebElement`
extension of `WebElement`.

The best way to get a WCheckBox from a test view is by using
[[SeleniumWComponentsWebDriver]] which has a method `findWCheckBox(By)`. This
can be used in conjunction with `com.github.bordertech.wcomponents.test.
selenium.ByLabel`, for example, to find a WCheckBox using its label's text.

``` java
@Test
public void testFindByLabel() {
  SeleniumWComponentsWebDriver driver = getDriver();
  String labelText = "Pick me!";
  SeleniumWCheckBoxWebElement checkBox =
    driver.findWCheckBox(new ByLabel(labelText, false));
  Assert.assertNotNull("Unable to find checkbox by label text", checkBox);
}
```

The `SeleniumWCheckBoxWebElement` extension provides:

- `boolean isEnabled()`;
- `String getValue()`;
- `boolean isChecked()`;
- methods provided by [[SeleniumWComponentInputWebElement]]; and
- methods provided by [[SeleniumWComponentWebElement]].

### Related Selenium components

- [[SeleniumWComponentInputWebElement]]
- [[SeleniumWComponentWebElement]]

## Custom design and behaviour

WCheckBox's limited palate of appearance options are designed to ensure a high
degree of consistency, accessibility and usability. The design and even
behaviour of a WCheckBox may be amended on an instance-by instance or
application-by-application basis using [[custom CSS|Adding custom CSS]] and/or
[[custom JavaScipt|Adding custom JavaScript]]. This display/behaviour is then
attached to a class-name added using the htmlClass property. For more
information see [[WComponents HTML class property]].

```java
// given WCheckBox cb
// to set class attribute values on the HTML output
cb.setHtmlClass("myMagicClass anotherMagicClass");
```

## Related components

- [[WCheckBoxSelect]]
- [[WRadioButton]]
- [[WToggleButton]]
- [[WComponent form controls]]

## Further information

- [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WCheckBox.html);
- [HTML Specification](https://html.spec.whatwg.org/multipage/forms.html#the-input-element);
- [[List of WComponents]].
