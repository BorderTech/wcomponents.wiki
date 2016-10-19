WSelectToggle is a component which creates a tool for selecting all or none of a group of [[WCheckBox]] and/or [[WCheckBoxSelect]] components. It may be output as text or a control which appears as a tri-state check box control.

## Contents

<!-- TOC depthFrom:2 depthTo:4 withLinks:1 updateOnSave:0 orderedList:0 -->

- [Contents](#contents)
- [Why use WSelectToggle](#why-use-wselecttoggle)
- [Accessibility](#accessibility)
	- [Labeling WSelectToggle](#labeling-wselecttoggle)
	- [Access keys](#access-keys)
- [HTML output](#html-output)
- [UI Properties](#ui-properties)
	- [The renderAs property](#the-renderas-property)
	- [The disabled property](#the-disabled-property)
- [Related components](#related-components)
- [Further information](#further-information)

<!-- /TOC -->

## Why use WSelectToggle

If a UI involves a coherent group of check boxes (either individual [[WCheckBox]] components or as a [[WCheckBoxSelect]]) and it is reasonable for a user to select or deselect all of the check boxes within a specified part of the UI then it is appropriate to provide a WSelectToggle to allow them to do this.

## Accessibility

WSelectToggle is output as either a single button element with `role="checkbox"` or a pair of buttons with `role="radio"` (based on [the `renderAs` property](#the-renderas-property)). In both cases the buttons are also marked as controlling the controlled components. Even with this, though, the purpose of the control may not be obvious, therefore the WSelectToggle _may_ be labelled.

### Labeling WSelectToggle

When [the `renderAs` property](#the-renderas-property) is `TEXT` it may be a little more clear to users what these controls do, when [the `renderAs` property](#the-renderas-property) is `CONTROL` however the UI may simply get a floating control which looks like an unlabelled check box. To overcome this a WSelectToggle may be associated with a [[WLabel]].

 - When a WSelectToggle is associated with a [[WLabel]] **and** [the `renderAs` property](#the-renderas-property) is `TEXT` the [[WLabel]] is placed within the WSelectToggle replacing the word "Select" (or equivalent).
 - When a WSelectToggle is associated with a [[WLabel]] **and** [the `renderAs` property](#the-renderas-property) is `CONTROL` the [[WLabel]] is placed immediately after the WSelectToggle as for a check box.

When a WSelectToggle has its [`renderAs` property](#the-renderas-property) set to `CONTROL` it _may_ be appropriate to use the [[toolTip|WComponents toolTip property]] or [[accessibleText|WComponents accessibleText property]] instead of being associated with a [[WLabel]], though these may result in other accessibility issues.

### Access keys

A [[WLabel]] `for` a WSelectToggle may be given an [[access key|Using Access Keys]] to provide rapid keyboard access.

## HTML output

The output of WSelectToggle depends upon the value of its [`renderAs` property](#the-renderas-property). When this is `TEXT` the WSelectToggle outputs a HTML span element wrapper containing a span element with the term "Select" (or the content of an associated [[WLabel]]) and two HTML button elements; otherwise the output is a single HTML button element.

## UI Properties

The following are the properties of WSelectToggle which are available for manipulation within an application and which have a UI or interaction consequence.

### The renderAs property

This property determines the appearance of the WSelectToggle. It has two possible values:

  - `TEXT` the control is rendered as two text buttons.
  - `CONTROL` (default) the control is rendered as a button with the appearance of a tri-state check box. The state of the tri-state check box is determined by the selected state of the controlled [[WCheckBox]] &/or [[WCheckBoxSelect]] controls where checked means all controlled check boxes are selected, uncheck means none are selected and the indeterminate state indicates that some are selected.

This property is set using `setRenderAsText(boolean)`

``` java
// to set renderAs to TEXT
mySelectToggle.setRenderAsText(true);
// to revert it to CONTROL
mySelectToggle.setRenderAsText(false);
```

### The disabled property

A WSelectToggle may be disabled on page load. When disabled the WSelectToggle will not respond to user input or interaction. This property may be used in conjunction with [[WSubordinateControl]] controls to enable or disable content without making another server call.

## Related components

  - [[WCheckBox]]
  - [[WCheckBoxSelect]]

## Further information

  - [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WSelectToggle.html);
  - [[List of WComponents]].
