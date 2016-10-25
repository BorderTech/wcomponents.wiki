WPartialDateField is a component for creating an input which is able to accept text or numeric input representing a date or parts of a date.

**NOTE** WPartialDateField **does not** provide date input. It provides text (String) input which may, under some circumstances, be able to be parsed into a date or may be read as **ambiguously** representing parts of a date. If you require date input then you should use [[WDateField]].

## Contents

<!-- TOC depthFrom:2 depthTo:3 withLinks:1 updateOnSave:0 orderedList:0 -->

- [Contents](#contents)
- [Why use WPartialDateField](#why-use-wpartialdatefield)
- [Accessibility](#accessibility)
	- [Labeling a WPartialDateField](#labeling-a-wpartialdatefield)
- [HTML output](#html-output)
- [Date formats](#date-formats)
- [UI Properties](#ui-properties)
	- [The disabled property](#the-disabled-property)
	- [The hidden property](#the-hidden-property)
	- [The readOnly property](#the-readonly-property)
	- [The required property](#the-required-property)
	- [The toolTip property](#the-tooltip-property)
	- [The defaultSubmitButton](#the-defaultsubmitbutton)
- [Related components](#related-components)
- [Further information](#further-information)

<!-- /TOC -->

## Why use WPartialDateField

It is **very** difficult to justify WPartialDateField. It produces a text input which accepts any content then uses opaque algorithms to try to [parse the input](#date-formats) into parts of an unambiguous date. For almost all purposes date input should be done using [[WDateField]] and a date range (e.g. any date in June 2016) should be done using a set of [[WDateField]] components.

## Accessibility

WPartialDateField is a complex widget which contains aspects of a combo-box (to supply completion suggestions) but which also may contain an owned calendar-based date picker. Note, however, that this date picker may be dropped as it causes significant ambiguity in the use of WPartialDateField. The calendar based date picker works in the same way as the [[custom control version of WDateField|WDateField#custom-control]]. The combo-box nature of WPartialDateField works as per the [WAI-ARIA authoring practices](https://www.w3.org/TR/wai-aria-practices/#combobox).

### Labeling a WPartialDateField

All WPartialDateFields in a UI must be associated with a label or otherwise have their usage and intent exposed to all users. This may be done using (in order of preference):

  - [[WLabel]] or by using the WPartialDateField in a [[WField]] (preferred) this is required if the label must be visible in the
UI; or
  - using the [[toolTip|WComponents toolTip property]] property if the label does not have to be visible in the UI; or
  - using the [[accessibleText|WComponents accessibleText property]] property of WPartialDateField.

When designing a UI containing a WPartialDateField the [[WLabel]] **must** be placed immediately **before or above** the control.

A WPartialDateField which is _not_ appropriately labelled may display an [[unlabelled control warning|unlabelled inputs]].

## HTML output

A WPartialDateField will output a HTML div element which includes a HTML input element in the text state and a button element. It may contain transient list artefact comprising a HTML span element with an appropriate role and (when the calendar is launched) a HTML div element with table, select, input and button element descendants. WPartialDateField must not be placed into any [[component which has a content model of phrase content|WComponent content models#components-which-require-phrasing-content]].

If the [`readOnly` property](#the-readonly-property) is set then the output will be a HTML span element containing the text value of the component.

## Date formats

WPartialDateField accepts all date formats supported by the non-HTML5 version of [[WDateField|WDateField#supported-date-formats]]. In English additional entry formats for partial dates are:

  - M y,
  - MON y,
  - M yyyy,
  - MON yyyy,
  - MONy,
  - MONyy,
  - MONyyyy,
  - MMyy,
  - MMyyyy,
  - yyyyMM,
  - yyyyM,
  - y,
  - yyyy,
  - M,
  - MM,
  - MON,
  - d M,
  - M d,
  - dM,
  - Md,
  - dMM,
  - MMd,
  - ddMM,
  - MMdd,
  - ddM,
  - Mdd,
  - d MON,
  - MON d,
  - dd MON,
  - MON dd,
  - dMON,
  - MONd,
  - ddMON,
  - MONdd,
  - d,
  - dd yyyy,
  - ddyyyy,
  - ddyy,
  - dd yy

In English all dates are displayed in the unambiguous format dd MON yyyy for full date equivalents and the equivalent for any given part of a partial date.

## UI Properties

The following are the properties of WPartialDateField which are available for manipulation within an application and which have a UI or user input consequence.

### The disabled property

A WPartialDateField may be disabled on page load. When disabled the WPartialDateField will not respond to user input or interaction.

This property may be used in conjunction with [[WSubordinateControl]] controls to enable or disable content without making another server call.

### The hidden property

A WPartialDateField may be hidden on page load. When hidden the WPartialDateField is not available to any compliant user agent. It is present in the source and is not obscured in any way. This property is determined by a [[WSubordinateControl]]. When a WPartialDateField is hidden a [[WLabel]] associated with it is also hidden.

### The readOnly property

The readOnly property changes the output rendering of the WPartialDateField so that it appears as text output of the value of the control (converted to a predetermined human readable format). The control is not able to be interacted with by the user and does not return any value back to the application.

A WPartialDateField in a `readOnly` state may be the target of a [[WSubordinateControl]] or [[WAjaxControl]] If it is the target of an AJAX action its state may be changed to remove the `readOnly` setting.

### The required property

This property marks a WPartialDateField as being a mandatory field in the UI. The [[WLabel]] for the component is also decorated with a visual indicator that the component is mandatory.

### The toolTip property

See [[toolTip|WComponents toolTip property]]. This property may be used to create an accessible label equivalent for the component if the application design precludes the presentation of a visible label.

### The defaultSubmitButton

This property is used to create a relationship between the WPartialDateField and a [[WButton]] for controlling form submission when the user presses the `ENTER` key. This is discussed in more detail in [[Implicit form submission]].

This setting is not used if the WPartialDateField is in a [`readOnly` state](#the-readonly-property) or is also a trigger for a [[WAjaxControl]].

## Related components

  - [[WDateField]]
  - [[WComponent form controls]]

## Further information

  - [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WPartialDateField.html);
  - [HTML Specification](https://html.spec.whatwg.org/multipage/forms.html#the-input-element);
  - [[List of WComponents]].
