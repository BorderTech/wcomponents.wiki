WProgressBar is a component for creating progress bars (or progress bar emulators in non-HTML5 compliant user agents).

## Contents

<!-- TOC depthFrom:2 depthTo:3 withLinks:1 updateOnSave:0 orderedList:0 -->

- [Contents](#contents)
- [When to use](#when-to-use)
- [Accessibility](#accessibility)
- [Appearance](#appearance)
- [Creating WProgressBar](#creating-wprogressbar)
- [HTML output](#html-output)
- [UI Properties](#ui-properties)
	- [The ProgressBarType property](#the-progressbartype-property)
	- [The UnitType property](#the-unittype-property)
	- [The value property](#the-value-property)
	- [The max property](#the-max-property)
	- [The hidden property](#the-hidden-property)
	- [The toolTip property](#the-tooltip-property)
- [Further information](#further-information)

<!-- /TOC -->

## When to use

WProgressBar should be used to provide an indication of the state of progress through a linear process. From the [HTML specification](https://html.spec.whatwg.org/multipage/forms.html#the-progress-element):

> The progress element represents the completion progress of a task. The progress is either indeterminate, indicating that progress is being made but that it is not clear how much more work remains to be done before the task is complete (e.g. because the task is waiting for a remote host to respond), or the progress is a number in the range zero to a maximum, giving the fraction of work that has so far been completed.

If a process cannot be deemed to be a task through which one can logically progress then a WProgressBar may not be the most useful element. A progress bar is a rather blunt instrument and it cannot be used to provide a clear indication of the actual level of progress if a task has many steps. As an example, it would be difficult for most users to determine the difference between completion of 42 and 43 steps of a 100 step process. Then again, if your process has 100 steps is it one which is suited to being a web application?

## Accessibility

WProgressBar merely indicates progress but does not, in itself, indicate **what** is being measured. The context of the progress bar should be such that it is clear what the progress indicates. In addition the WProgressBar should be labelled. This can be done using a [[WLabel]] (which may be hidden) or by setting the [[toolTip|WComponents toolTip property]] or [[accessibleText|WComponents accessibleText property]] of the WProgressBar.

## Appearance

The progress element, where supported, is allowed to be styled by the browser so as to maximise usability. It is considered that the user of a particular browser will have maximum familiarity with the controls of that browser.

  - Safari (OS X) (other browsers on OS X are very similar):

  ![WProgressBar Safari OS X](img/WProgressBar-safari.png)

  - Internet Explorer 11 / Windows 7:

  ![WProgressBar Internet Explorer 11 / Windows 7](img/WProgressBar-ie11.png)

  - Firefox / Windows 7:

  ![WProgressBar Firefox / Windows 7](img/WProgressBar-ff-windows.png)

  - Chrome / Windows 7:

  ![WProgressBar Chrome / Windows 7](img/WProgressBar-chrome-windows.png)

## Creating WProgressBar

WProgressBar has four constructors which may be used to set various default properties.

  1. The default constructor will create a WProgressBar with [ProgressBarType.NORMAL](#the-progressbartype-property) and [UnitType.FRACTION](#the-unittype-property).

  ``` java
  WProgressBar bar = new WProgressBar();
  ```

  2. A constructor taking a single int argument will create a WProgressBar with [ProgressBarType.NORMAL](#the-progressbartype-property) and [UnitType.FRACTION](#the-unittype-property) and a [maximum value](#the-max-property).

  ``` java
  // max of 10
  WProgressBar barWithMax = new WProgressBar(10);
  ```

  3. A WProgressBar may be constructed with specified [ProgressBarType](#the-progressbartype-property) and [UnitType](#the-unittype-property).

  ``` java
  WProgressBar progress = new WProgressBar(ProgressBarType.SMALL,
      UnitType.PERCENT);
  ```

  4. A WProgressBar may be constructed with specified [ProgressBarType](#the-progressbartype-property), [UnitType](#the-unittype-property) and [maximum value](#the-max-property).

  ``` java
  WProgressBar progress = new WProgressBar(ProgressBarType.SMALL,
      UnitType.PERCENT, 10);
  ```

## HTML output

WProgressBar outputs a [HTML progress element](https://html.spec.whatwg.org/multipage/forms.html#the-progress-element) containing a set of nested [HTML span elements](https://html.spec.whatwg.org/multipage/semantics.html#the-span-element) with appropriate roles and attributes to provide accessible progress indicator emulation in non-conforming user agents.

## UI Properties

The following are the properties of WProgressBar which are available for manipulation within an application and which have a UI or interaction consequence.

### The ProgressBarType property

This property indicates the rendering type for the WProgressBar and is analogous to setting its size. It can be set in a constructor or a standard accessor method. WProgressBar currently supports two sizes:

  - `NORMAL` (default) uses the normal font size

    ![ProgressBarType.NORMAL Safari OS X](img/WProgressBar-safari.png)

  - `SMALL` uses a smaller font size which renders a smaller progress bar

    ![ProgressBarType.SMALL Safari OS X](img/WProgressBar-safari-small.png)

``` java
WProgressBar progress = new WProgressBar(ProgressBarType.NORMAL,
    UnitType.FRACTION);

// or using the accessor
progress.setProgressBarType(ProgressBarType.SMALL);
```

### The UnitType property

This property is used to indicate how the output of the progress bar should be indicated in non-HTML5 compliant user agents and in the toolTip of HTML5 compliant user agents. It can be set in a constructor or a standard accessor method. The available settings for this property are:

  - `FRACTION` (default) in which the output is expressed as `value` followed by the string `/` followed by `max`; or
  - `PERCENT` in which the output is expressed as `value` as a percentage of `max`;

This property does not affect the visible output in user agents which support the HTML5 progress element.

``` java
WProgressBar progress = new WProgressBar(ProgressBarType.NORMAL,
    UnitType.FRACTION);

// or using the accessor
progress.setUnitType(UnitType.PERCENT);
```

### The value property

This property indicates the current point in the progress and is most usually determined programmatically but may be specified explicitly. It must be greater than or equal to ZERO (0) and less than or equal to the value of the max property.

``` java
// if we are step 8 of n steps:
progressbar.setValue(8);
```

### The max property

This property indicates the total number of steps in the process to which the progress bar relates. It is commonly determined programmatically but may be specified. It can be set in a constructor or a standard accessor method. If defined it must be greater than ZERO (0).

``` java
// max of 10
WProgressBar barWithMax = new WProgressBar(10);

// or using accessor
barWithMax.setMax(20);

// to remove a previously set maximum set it to 0
barWithMax.setMax(0);
```

### The hidden property

A WProgressBar may be hidden on page load. When hidden the WProgressBar is not available to any compliant user agent. It is present in the source and is not obscured in any way. This property is determined by a [[WSubordinateControl]]. If a WProgressBar is hidden then a [[WLabel]] associated with it is also hidden.

### The toolTip property

See [[toolTip|WComponents toolTip property]]. The toolTip will always contain the string equivalent of the calculation of the output property.

## Further information

  - [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WProgressBar.html);
  - [[List of WComponents]].
