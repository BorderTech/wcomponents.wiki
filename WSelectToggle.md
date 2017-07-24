WSelectToggle is a component which creates a tool for selecting all or none of a set of [[WCheckBox]] and/or [[WCheckBoxSelect]] components.

## Contents

<!-- TOC depthFrom:2 depthTo:4 withLinks:1 updateOnSave:0 orderedList:0 -->

- [Contents](#contents)
- [Why use WSelectToggle](#why-use-wselecttoggle)
  - [Sample appearance](#sample-appearance)
  - [When not to use](#when-not-to-use)
- [Creating WSelectToggle](#creating-wselecttoggle)
  - [Toggleable WComponents](#toggleable-wcomponents)
  - [Setting targets](#setting-targets)
- [Accessibility](#accessibility)
  - [Labeling WSelectToggle](#labeling-wselecttoggle)
  - [Placing WSelectToggle](#placing-wselecttoggle)
  - [Access keys](#access-keys)
- [Display modes](#display-modes)
- [Disabling](#disabling)
- [HTML output](#html-output)
- [Related components](#related-components)
- [Further information](#further-information)

<!-- /TOC -->

## Why use WSelectToggle

If a UI involves a coherent group of check boxes (either individual [[WCheckBox]] components or as a [[WCheckBoxSelect]]) and it is reasonable for a user to select or deselect all of the check boxes within a specified part of the UI then it is appropriate to provide a WSelectToggle to allow them to do this.

### Sample appearance

WSelectToggle's appearance is determined by the [display mode](#display-modes).

- A WSelectToggle in text-like display mode (no selection)

  ![A WSelectToggle in text mode](img/WSelectToggle-text.png)

- A WSelectToggle in check-box-like display mode (no selection)

  ![A WSelectToggle in checkbox mode](img/WSelectToggle-control.png)
  
### When not to use

WSelectToggle is not appropriate if the target contains only a single (interactive) checkbox (either a single [[WCheckBox]] or a [[WCheckBoxSelect]] with one option) or if the target does not contain any [toggleable components](#toggleable-wcomponents).

If the overwhelmingly most common use-case is for the user to select a very small number (maybe around 0-3) checkboxes from a rather large group; or commonly select several to many (with a reasonably large proportion left in the other state) of the available options then it _may_ not be appropriate to use a WSelectToggle as in this case it may be less effort to select the individual options.

If the use case requires a user to make **explicit selection** of options in an **attempt** to "enforce" a business rule then WSelectToggle should not be used.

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

### Toggleable WComponents

WSelectToggle acts on any of the following when they are in an interactive state:

- [[WCheckBox]];
- [[WCheckBoxSelect]]; and/or
- rows of a [[WTable]] which has multiple row selection (though this is under review as [[WTable]] has its own in-built equivalent control).

### Setting targets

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

## Accessibility

WSelectToggle is output as either a single button element with `role="checkbox"` or a pair of buttons with `role="radio"` (based on [display mode](#display-modes)). In both cases the buttons are also marked as controlling the [target component(s)](#setting-the-target). Even with this, though, the purpose of the control may not be obvious, therefore the WSelectToggle _may_ be labelled.

### Labeling WSelectToggle

WSelectToggle _should_ be labelled but this is not mandatory. The default state of an unlabelled WSelectToggle is _arguably_ accessible (certainly if in [text-like display mode](#display-modes)) but this can be improved by associating the WSelectToggle with a [[WLabel]]. This can be done directly or through using the WSelectToggle as the input control in a [[WField]].

``` java
// with WSelectToggle toggle
WLabel selectAllNoneLabel = new WLabel("I WANT IT ALL", toggle);

// OR
// if we already have a WLabel `label`
label.setForComponent(toggle);

//OR
// Using WFieldLayout.addField with WFieldLayout layout
layout.addField("Everything please", toggle);
```

This association can certainly improve usability since whilst when in [text-like display mode](#display-modes) it may be a little more clear to users what these controls do; when in [check-box-like display mode](#display-modes) a WSelectToggle without a [[Wlabel]] is simply a control which looks like an unlabelled check box.

The effect of associating a WSelectToggle with a [[WLabel]] is as follows:

- when in [text-like display mode](#display-modes) the [[WLabel]] is placed within the WSelectToggle replacing the word "Select" (or equivalent).

![A labelled WSelectToggle in text mode](img/WSelectToggle-text-label.png)

- when in [check-box-like display mode](#display-modes) the [[WLabel]] is placed immediately after the WSelectToggle as for a [[check box|WCheckBox]].

 ![A labelled WSelectToggle in control mode](img/WSelectToggle-control-label.png)

When a WSelectToggle has a [check-box-like display mode](#display-modes) it _may_ be appropriate to use the [[toolTip|WComponents toolTip property]] or [[accessibleText|WComponents accessibleText property]] instead of being associated with a [[WLabel]], though these may result in other accessibility issues.

### Placing WSelectToggle

In general a WSelectToggle should be placed immediately **before or above** the controlled component/container. At the very least it is **strongly recommended** that the WSelectToggle should be in the UI in visual order **before or above** the controlled component and should be associated with the controlled component by context. The `aria-controls` attribute set on the interactive control(s) output from WSelectToggle is not available to users not reliant on specific AT.

When a [[WLabel]] is associated with a WSelectToggle is does not matter where the [[WLabel]] is placed in the UI **except** that caution must be used when using [[WPanel]] Layouts as the [[WLabel]] _may_ leave an [[empty container|WComponents without UI artefacts#empty-sub-component-containers]]. See [[WComponents without UI artefacts|WComponents without UI artefacts#wradiobutton-wcheckbox-and-wselecttoggle]] for more information.

### Access keys

A [[WLabel]] `for` a WSelectToggle may be given an [[access key|Using access keys]] to provide rapid keyboard access.

## Display modes

WSelectToggle may appear as a single tri-state check-box-like control or a pair of text-like controls. The default appearance is as a tri-state check-box. To leverage the text-like appearance one would use `setRenderAsText(true)`.

``` java
// to set display mode to text-like
mySelectToggle.setRenderAsText(true);
// to revert to check-box-like:
mySelectToggle.setRenderAsText(false);
```

- A WSelectToggle in 'text-like' display mode with no selected controlled components

  ![A WSelectToggle in text mode](img/WSelectToggle-text.png)

- A WSelectToggle in 'text-like' display mode with some selected controlled components

  ![A WSelectToggle in text mode and mixed state](img/WSelectToggle-text-mixed.png)

- A WSelectToggle in 'text-like' display mode with all selected controlled components

  ![A WSelectToggle in text mode and selected state](img/WSelectToggle-text-selected.png)

- A WSelectToggle in 'check-box-like' display mode with no selected controlled components

  ![A WSelectToggle in 'check-box-like' mode](img/WSelectToggle-control.png)

- A WSelectToggle in 'check-box-like' display mode with some selected controlled components

  ![A WSelectToggle in 'check-box-like' mode and mixed state](img/WSelectToggle-control-mixed.png)

- A WSelectToggle in 'check-box-like' display mode with all selected controlled components

  ![A WSelectToggle in 'check-box-like' mode and selected state](img/WSelectToggle-control-selected.png)

## Disabling

A WSelectToggle may be disabled on page load. When disabled the WSelectToggle will not respond to user input or interaction. This property may be used in conjunction with [[WSubordinateControl]] controls to enable or disable content without making another server call.

## HTML output

The output of WSelectToggle depends upon the value of its [display mode](#display-modes). When this is 'text-like' the WSelectToggle outputs a [HTML span element](https://html.spec.whatwg.org/multipage/semantics.html#the-span-element) wrapper containing a [span element](https://html.spec.whatwg.org/multipage/semantics.html#the-span-element) with the term "Select" (or the content of an associated [[WLabel]]) and two [HTML button elements](https://html.spec.whatwg.org/multipage/forms.html#the-button-element); otherwise the output is a single [HTML button element](https://html.spec.whatwg.org/multipage/forms.html#the-button-element). In both cases the output includes interactive, form bound control(s) and therefore may not be used in any context where the content model [[forbids this content category|WComponent content models#components-which-must-not-include-interactive-controls]].

## Related components

- [[WCheckBox]]
- [[WCheckBoxSelect]]

## Further information

- [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WSelectToggle.html);
- [[List of WComponents]].
