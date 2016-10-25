WSelectToggle is a component which creates a tool for selecting all or none of a set of [[WCheckBox]] and/or [[WCheckBoxSelect]] components.

## Contents

<!-- TOC depthFrom:2 depthTo:4 withLinks:1 updateOnSave:0 orderedList:0 -->

- [Contents](#contents)
- [Sample appearance](#sample-appearance)
- [Why use WSelectToggle](#why-use-wselecttoggle)
	- [When not to use](#when-not-to-use)
- [Accessibility](#accessibility)
	- [Labeling WSelectToggle](#labeling-wselecttoggle)
	- [Placing WSelectToggle](#placing-wselecttoggle)
	- [Access keys](#access-keys)
- [Toggleable WComponents](#toggleable-wcomponents)
- [Creating WSelectToggle](#creating-wselecttoggle)
- [Setting the target](#setting-the-target)
- [HTML output](#html-output)
- [UI Properties](#ui-properties)
	- [The renderAs property](#the-renderas-property)
	- [The disabled property](#the-disabled-property)
- [Related components](#related-components)
- [Further information](#further-information)

<!-- /TOC -->

## Sample appearance

WSelectToggle's appearance is determined by the [`renderAs` property](#the-renderas-property).

  - A WSelectToggle in `TEXT` mode (no selection)

  ![A WSelectToggle in text mode](img/WSelectToggle-text.png)

  - A WSelectToggle in `CONTROL` mode (no selection)

  ![A WSelectToggle in control mode](img/WSelectToggle-control.png)

## Why use WSelectToggle

If a UI involves a coherent group of check boxes (either individual [[WCheckBox]] components or as a [[WCheckBoxSelect]]) and it is reasonable for a user to select or deselect all of the check boxes within a specified part of the UI then it is appropriate to provide a WSelectToggle to allow them to do this.

### When not to use

WSelectToggle is not appropriate if the target contains only a single (interactive) checkbox (either a single [[WCheckBox]] or a [[WCheckBoxSelect]] with one option) or if the target does not contain any [toggleable components](#toggleable-wcomponents).

If the overwhelmingly most common use-case is for the user to select a very small number (maybe around 0-3) checkboxes from a rather large group; or commonly select several to many (with a reasonably large proportion left in the other state) of the available options then it _may_ not be appropriate to use a WSelectToggle as in this case it may be less effort to select the individual options.

If the use case requires a user to make **explicit selection** of options in an attempt to "enforce" a business rule then WSelectToggle should not be used.

## Accessibility

WSelectToggle is output as either a single button element with `role="checkbox"` or a pair of buttons with `role="radio"` (based on [the `renderAs` property](#the-renderas-property)). In both cases the buttons are also marked as controlling the [target component(s)](#setting-the-target). Even with this, though, the purpose of the control may not be obvious, therefore the WSelectToggle _may_ be labelled.

### Labeling WSelectToggle

WSelectToggle _should_ be labelled but this is not mandatory. The default state of an unlabelled WSelectToggle is _arguably_ accessible (certainly if in [`TEXT` mode](#the-renderas-property)) but this can be improved by associating the WSelectToggle with a [[WLabel]]. This can be done directly or through using the WSelectToggle as the input control in a [[WField]].

``` java
// with WSelectToggle toggle
WLabel selectAllNoneLabel = new WLabel("Select all states and territories", toggle);

// OR
// if we already have a WLabel `label`
label.setForComponent(toggle);

//OR
// Using WFieldLayout.addField with WFieldLayout layout
layout.addField("Select all states and territories", toggle);
```

This association can certainly improve usability since whilst when in [`TEXT` mode](#the-renderas-property) it may be a little more clear to users what these controls do; when in [`CONTROL` mode](#the-renderas-property) a WSelectToggle without a [[Wlabel]] is simply a control which looks like an unlabelled check box.

The effect of associating a WSelectToggle with a [[WLabel]] is as follows:

 - when in [`TEXT` mode](#the-renderas-property) the [[WLabel]] is placed within the WSelectToggle replacing the word "Select" (or equivalent).

![A labelled WSelectToggle in text mode](img/WSelectToggle-text-label.png)

 - when in [`CONTROL` mode](#the-renderas-property) the [[WLabel]] is placed immediately after the WSelectToggle as for a [[check box|WCheckBox]].

 ![A labelled WSelectToggle in control mode](img/WSelectToggle-control-label.png)

When a WSelectToggle has its [`renderAs` property](#the-renderas-property) set to `CONTROL` it _may_ be appropriate to use the [[toolTip|WComponents toolTip property]] or [[accessibleText|WComponents accessibleText property]] instead of being associated with a [[WLabel]], though these may result in other accessibility issues.

### Placing WSelectToggle

In general a WSelectToggle should be placed immediately **before or above** the controlled component/container. At the very least it is **strongly recommended** that the WSelectToggle should be in the UI in visual order **before or above** the controlled component and should be associated with the controlled component by context. The `aria-controls` attribute set on the interactive control(s) output from WSelectToggle is not available to users not reliant on specific AT.

When a [[WLabel]] is associated with a WSelectToggle is does not matter where the [[WLabel]] is placed in the UI **except** that caution must be used when using [[WPanel]] Layouts as the [[WLabel]] _may_ leave an [[empty container|WComponents without UI artefacts#empty-sub-component-containers]]. See [[WComponents without UI artefacts|WComponents without UI artefacts#wradiobutton-wcheckbox-and-wselecttoggle]] for more information.

### Access keys

A [[WLabel]] `for` a WSelectToggle may be given an [[access key|Using access keys]] to provide rapid keyboard access.

## Toggleable WComponents

WSelectToggle acts on any of the following when they are in an interactive state:

  - [[WCheckBox]];
  - [[WCheckBoxSelect]]; and/or
  - rows of a [[WTable]] which has multiple row selection (though this is under review as [[WTable]] has its own in-built equivalent control).

## Creating WSelectToggle

WSelectToggle has two constructors: the default constructor and one which accepts a WComponent argument. WSelectToggle toggles the state of [[WCheckBox]], [[WCheckBoxSelect]] or multi-selectable rows in a [[WTable]] (under review) but the target WComponent may be any _identifiable_ container component (such as a [[WPanel]]) which contains some or all of these.

``` java
// default constructor
WSelectToggle toggle = new WSelectToggle();

// accept a target component
WFieldSet selectableFieldSet = new WFieldSet("Select some...");
WSelectToggle panelToggle = new WSelectToggle(selectableFieldSet);
// the individual selectable components can be added to the
// WFieldSet at any time.
```

If the WComponent target does not contain any items which can have their selected state changed by WSelectToggle the WSelectToggle will still be in the UI but it will be useless. So **don't do this**!

``` java
// WMultiSelectPair is not affected by WSelectToggle (yet)
WMultiSelectPair target = new WMultiSelectPair();
// This will not do anything but look "pretty"
WSelectToggle toggle = new WSelectToggle(target);
```

More subtly, if the target WComponent does not have an id then WSelectToggle will not be able to target it even if it contains toggleable components. Therefore [[WContainer]] cannot be used as the WSelectToggle target WComponent.

## Setting the target

WSelectToggle has a WComponent target. It is expected that this target will, at the very least, be or include a [toggleable component](#toggleable-wcomponents) and the target **should** include more than one individual interactive checkbox (or row). If the WSelectToggle does not target a [toggleable component](#toggleable-wcomponents) nor contains one or more [toggleable component](#toggleable-wcomponents) then the WSelectToggle is still outputinto the UI but is useless.

If the WSelectToggle targets a component which is or contains exactly one interactive checkbox (or row) then it is **almost** useless: the same effect is obtained by the user simply toggling the control directly.

Perhaps the most useful target WComponent is a [[WCheckBoxSelect]].

``` java
// given WCheckBoxSelect cbSelect and
// WSelectToggle toggle
toggle.setTarget(cbSelect);
```

The target could be an identifiable container component such as [[WFieldSet]], [[WSection]] or [[WPanel]].

``` java
// given WPanel panel and
// WSelectToggle toggle
toggle.setTarget(panel);
```

If the target is not a toggleable component and does not contain any interactive toggleable components then the WSelectToggle will simply do nothing. WSelectToggle must have a target with an `id` to be able to work therefore one cannot set a [[WContainer]] as the target even if it contains toggleable controls.

``` java
// given WContainer container and WSelectToggle toggle
// this will result in a WSelectToggle which does not work
toggle.setTarget(container);
```

## HTML output

The output of WSelectToggle depends upon the value of its [`renderAs` property](#the-renderas-property). When this is `TEXT` the WSelectToggle outputs a [HTML span element](https://html.spec.whatwg.org/multipage/semantics.html#the-span-element) wrapper containing a [span element](https://html.spec.whatwg.org/multipage/semantics.html#the-span-element) with the term "Select" (or the content of an associated [[WLabel]]) and two [HTML button elements](https://html.spec.whatwg.org/multipage/forms.html#the-button-element); otherwise the output is a single [HTML button element](https://html.spec.whatwg.org/multipage/forms.html#the-button-element). In both cases the output includes interactive, form bound control(s) and therefore may not be used in any context where the content model [[forbids this content category|WComponent content models#components-which-must-not-include-interactive-controls]].

## UI Properties

The following are the properties of WSelectToggle which are available for manipulation within an application and which have a UI or interaction consequence.

### The renderAs property

This property determines the appearance of the WSelectToggle. It has two possible values:

  - `TEXT` the control is rendered as two text buttons.
  - `CONTROL` (default) the control is rendered as a button with the appearance of a tri-state check box. The state of the tri-state check box is determined by the selected state of the controlled [[WCheckBox]] &/or [[WCheckBoxSelect]] controls where checked means all controlled check boxes are selected, uncheck means none are selected and the indeterminate state indicates that some are selected.

This property is set using `setRenderAsText(boolean)`.

``` java
// to set renderAs to TEXT
mySelectToggle.setRenderAsText(true);
// to revert it to CONTROL
mySelectToggle.setRenderAsText(false);
```

  - A WSelectToggle in `TEXT` mode with no selected controlled components

  ![A WSelectToggle in text mode](img/WSelectToggle-text.png)

  - A WSelectToggle in `TEXT` mode with some selected controlled components

  ![A WSelectToggle in text mode and mixed state](img/WSelectToggle-text-mixed.png)

  - A WSelectToggle in `TEXT` mode with all selected controlled components

  ![A WSelectToggle in text mode and selected state](img/WSelectToggle-text-selected.png)

  - A WSelectToggle in `CONTROL` mode (no selection)

  ![A WSelectToggle in control mode](img/WSelectToggle-control.png)

  - A WSelectToggle in `CONTROL` mode with some selected controlled components

  ![A WSelectToggle in control mode and mixed state](img/WSelectToggle-control-mixed.png)

  - A WSelectToggle in `CONTROL` mode with all selected controlled components

  ![A WSelectToggle in control mode and selected state](img/WSelectToggle-control-selected.png)


### The disabled property

A WSelectToggle may be disabled on page load. When disabled the WSelectToggle will not respond to user input or interaction. This property may be used in conjunction with [[WSubordinateControl]] controls to enable or disable content without making another server call.

## Related components

  - [[WCheckBox]]
  - [[WCheckBoxSelect]]

## Further information

  - [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WSelectToggle.html);
  - [[List of WComponents]].
