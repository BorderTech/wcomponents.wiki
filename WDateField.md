WDateField is a component for creating a date input field or reporting a date.

## Contents

<!-- TOC depthFrom:2 depthTo:3 withLinks:1 updateOnSave:0 orderedList:0 -->

- [Contents](#contents)
- [Accessibility](#accessibility)
	- [Custom control](#custom-control)
	- [Read-only](#read-only)
	- [Labeling a WDateField](#labeling-a-wdatefield)
- [Creating a WDateField](#creating-a-wdatefield)
- [Sample screen captures](#sample-screen-captures)
	- [Native control](#native-control)
	- [Custom control](#custom-control)
- [HTML output](#html-output)
- [Supported date formats](#supported-date-formats)
- [UI Properties](#ui-properties)
	- [The date property](#the-date-property)
	- [The readOnly property](#the-readonly-property)
	- [The min property](#the-min-property)
	- [The max property](#the-max-property)
	- [The disabled property](#the-disabled-property)
	- [The hidden property](#the-hidden-property)
	- [The required property](#the-required-property)
	- [The toolTip property](#the-tooltip-property)
	- [The defaultSubmitButton](#the-defaultsubmitbutton)
	- [Default focus](#default-focus)
	- [The htmlClass property](#the-htmlclass-property)
- [Related components](#related-components)
- [Further information](#further-information)

<!-- /TOC -->

## Accessibility

When in an interactive mode WDateField will use the browser's native date input where possible. When not in a [read-only mode](#the-readonly-property) the WDateField **must** be labelled (see [below](#labeling-a-wdatefield)).

### Custom control

If the browser does not provide a native input a custom control set is provided which is completely keyboard driveable and implemented in accordance with [WAI-ARIA guidelines](http://www.w3.org/TR/wai-aria-practices/#datepicker). The control provides a calendar based date picker and autocomplete suggestions if the user types directly into the input field.

The displayed value of the custom control is theme dependent. The default is an internationalised unambiguous format.

### Read-only

When [read-only](#the-readonly-property) the date is output in a [HTML time element](https://html.spec.whatwg.org/multipage/semantics.html#the-time-element) which provides for a machine-readable form of the date. **Note** [[WAbbrText]] must not be used to provide machine-readable dates.

### Labeling a WDateField

All WDateFields in a UI must be associated with a label or otherwise have their usage and intent exposed to all users. This may be done using (in order of preference):

  - [[WLabel]] or by using the WDateField in a [[WField]] (preferred) this is required if the label must be visible in the
UI; or
  - using the [[toolTip|WComponents toolTip property]] property if the label does not have to be visible in the UI; or
  - using the [[accessibleText|WComponents accessibleText property]] property of WDateField.

When designing a UI containing a WDateField the [[WLabel]] **must** be placed immediately **before or above** the control.

A WDateField which is _not_ appropriately labelled may display an [[unlabelled control warning|unlabelled inputs]].

## Creating a WDateField

There are two constructors for WDateField. A date is not set in either constructor.

``` java
WDateField dateField = new WDateField();

// create a WDateField with lenient date parsing
dateField = new WDateField(true);
```

## Sample screen captures

The images in this document show how WDateField is rendered in Google Chrome on OS X unless specified otherwise.

### Native control

  - Editable with no content:

  ![Screen shot of WDateField with no content](img/WDateField.png)
  - Editable with content:

  ![Screen shot of WDateField with content](img/WDateField-filled.png)
  - Read only with content:

  ![Screen shot of read-only WDateField with content](img/WDateField-readonly.png)
  - Editable, no content, focussed:

  ![Screen shot of focussed WDateField with no content](img/WDateField-focus.png)
  - Editable, no content, calendar date picker open:

  ![Screen shot of open WDateField with no content](img/WDateField-open.png)

### Custom control

The screen captures in this section are from Firefox 52 on OS X.

  - Editable with no content:

  ![Screen shot of WDateField custom control with no content](img/WDateField-custom.png)
  - Editable with content:

  ![Screen shot of WDateField custom control with content](img/WDateField-custom-filled.png)

  - Editable, no content, calendar date picker open:

  ![Screen shot of open WDateField custom control with no content](img/WDateField-custom-open.png)

  - Editable with input suggestions:

  ![Screen shot of WDateField custom control with input](img/WDateField-custom-suggestions.png)

## HTML output

If the user agent supports HTML inputs of type date then the native date control will be used but it will have a HTML `div` element wrapper.

Otherwise a WDateField will output a HTML `div` element which includes a HTML `input` element in the text state and a `button` element. If the calendar based picker is opened it will also contain a HTML `div` element and several other form controls. Under some use scenarios it may contain transient list artefact comprising a HTML `span` element with one or more child `span` elements. If the UI may be used with browsers which do not support native date inputs then WDateField **must not** be placed in any container WComponent which may only [[contain phrasing content|WComponent content models#components-which-require-phrasing-content]].

If the `readOnly` property is set then the output will be a [HTML time element](https://html.spec.whatwg.org/multipage/semantics.html#the-time-element) containing the text value of the component.

## Supported date formats

If the user agent supports input elements in the date state then the date format is determined by the user agent and is normally locale aware.

If the user agent does not support the date state then the formats for Date entry and display are dependent on the language being used and dates are displayed in the unambiguous format `dd MON yyyy`. In English entry formats for full dates are:

  - d M yy,
  - M d yy,
  - d M yyyy,
  - M d yyyy,
  - d MON yy,
  - d MON yyyy,
  - dd MON yy,
  - dd MON yyyy,
  - dMyy,
  - ddMMyyyy,
  - ddMMyy,
  - ddMMyyyy,
  - dMONyy,
  - dMONyyyy,
  - yyyy-MM-dd,
  - yyyyMMdd,
  - d/M/yy,
  - d/M/yyyy,
  - M/d/yy,
  - M/d/yyyy,
  - MMddyy,
  - MMddyyyy,
  - Mdyy,
  - Mdyyyy

The input field provides suggestions on user input. These suggestions are made using all of the [supported date formats](#supported-date-formats) which apply to the entered content. Upon leaving the input field the user entered date is converted to an unambiguous format if it matches a date using any of those [supported formats](#supported-date-formats).

## UI Properties

The following are the properties of WDateField which are available for manipulation within an application and which have a UI or user input consequence.

### The date property

This property is used to set the WDateField's value when the page loads.

``` java
// given WDateField datefield...
// set its date to today
dateField.setDate(new Date());
```

### The readOnly property

The readOnly property changes the output rendering of the WDateField so that it appears as text output of the value of the control (converted to a predetermined human readable, preferably unambiguous date format). The control is not able to be interacted with by the user and does not return any value back to the application.

A WDateField in a `readOnly` state may be the target of a [[WSubordinateControl]] or [[WAjaxControl]] If it is the target of an AJAX action its state may be changed to remove the `readOnly` setting.

### The min property

This property is used to set the earliest date which is acceptable if any date is entered by the user. If this property is set then this minimum date should be indicated in the [[WLabel]] for the component (for example in the [[WLabel]]'s hint). This property does not apply if the [`readOnly`](#the-readonly-property) property is `true`.

#### min does not imply mandatory

Setting a min will not automatically make the component mandatory. The `min` is validated only if the user has entered a date. To make a component mandatory use the `required` property. These properties may be used in conjunction to enforce a required minimum date entry by the user.

### The max property

This property is used to set the latest acceptable date which can be entered as a valid date. If set then the maximum date should be indicated to the user within the [[WLabel]] for the WDateField. This property does not apply if the [`readOnly`](#the-readonly-property) property is `true`.

### The disabled property

A WDateField may be disabled on page load. When disabled the WDateField will not respond to user input or interaction. This property may be used in conjunction with [[WSubordinateControl]] controls to enable or disable content without making another server call. This property does not apply if the [`readOnly`](#the-readonly-property) property is `true`.

### The hidden property

A WDateField may be hidden on page load. When hidden the WDateField is not available to any compliant user agent. It is present in the source and is not obscured in any way. This property is determined by a [[WSubordinateControl]]. When a WDateField is hidden a [[WLabel]] associated with it is also hidden.

### The required property

This property marks a WDateField as being a mandatory field in the UI. The [[WLabel]] for the component is also decorated with a visual indicator that the component is mandatory. This property does not apply if the [`readOnly`](#the-readonly-property) property is `true`.

### The toolTip property

See [[toolTip|WComponents toolTip property]]. This property may be used to create an accessible label equivalent for the component if the application design precludes the presentation of a visible label.

### The defaultSubmitButton

This property is used to create a relationship between the WDateField and a [[WButton]] for controlling form submission when the user presses the `ENTER` key. This setting is not used if the WDateField is also a [[WAjaxControl]].  This is discussed in more detail in [[Implicit form submission]].

This property does not apply if the WDateField is in a [`readOnly` state](#the-readonly-property) or is also a trigger for a [[WAjaxControl]].

### Default focus

A WDateField in an enabled, interactive state may be set as the default focus point for a page. If this is specified it **must** comply with accessibility principles regarding focus and not put users into a position where they may skip content required for full understanding of the current view. See [[Setting focus]] for more information.

### The htmlClass property

This property allows one or more values to be added to the component's input element (or wrapper element if in a read-only state). This can be used for fine-grain styling of specific components but should be used with care. For more information see [[WComponents HTML class property]].

## Related components

  - [[WPartialDateField]]
  - [[WComponent form controls]]

## Further information

  - [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WDateField.html);
  - [HTML Specification](https://html.spec.whatwg.org/multipage/forms.html#the-input-element);
  - [[List of WComponents]].
