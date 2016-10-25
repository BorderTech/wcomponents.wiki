WShuffler is a component designed to provide a mechanism for a user to set the order of a list of options. Its use is limited but is used, for example, to set the preferred order of columns in a user-configurable [[WTable]].

## Contents
<!-- TOC depthFrom:2 depthTo:3 withLinks:1 updateOnSave:0 orderedList:0 -->

- [Contents](#contents)
- [Sample appearance](#sample-appearance)
- [Why use WShuffler](#why-use-wshuffler)
- [Accessibility](#accessibility)
	- [Labeling a WShuffler](#labeling-a-wshuffler)
	- [Access Keys](#access-keys)
- [HTML output](#html-output)
- [UI Properties](#ui-properties)
	- [The rows property](#the-rows-property)
	- [The disabled property](#the-disabled-property)
	- [The hidden property](#the-hidden-property)
	- [The readOnly property](#the-readonly-property)
	- [The toolTip property](#the-tooltip-property)
- [Related components](#related-components)
- [Further information](#further-information)

<!-- /TOC -->

## Sample appearance

WShuffler is a compound control consisting of a multi-selectable [HTML select element](https://html.spec.whatwg.org/multipage/forms.html#the-select-element) and a set of buttons used to move the options within the select.

![A WShuffler](img/WShuffler.png)

## Why use WShuffler

WShuffler should be used when a fixed set of options may have a user-determined order. This may be, for example, to set the order of appearance of columns in a [[WTable]].

If the use case allows for the options to be deselected as well as re-ordered then [[WMultiSelectPair]] should be used with its [[`shuffle` property|WMultiSelectPair#the-shuffle-property]] set.

## Accessibility

### Labeling a WShuffler

All WShufflers in a UI must be associated with a label or otherwise have their usage and intent exposed to all users. This may be done using (in order of preference):

  - [[WLabel]] or by using the WShuffler in a [[WFieldLayout]] (preferred) this is _required_ if the label must be visible in the UI; or
  - using the [[toolTip|WComponents toolTip property]] property if the label does not have to be visible in the UI; or
  - using the [[accessibleText|WComponents accessibleText property]] property.

When designing a UI containing a WShuffler and a visible label the [[WLabel]] **must** be placed immediately **before** the WShuffler. This is done automatically by [[WField]].

A WShuffler which is _not_ appropriately labelled may display an [[unlabelled control warning|unlabelled inputs]].

### Access Keys

A [[WLabel]] for a WShuffler may be given an [[access key|Using access keys]] to provide rapid keyboard access.

## HTML output

WShuffler outputs a [HTML fieldset element](https://html.spec.whatwg.org/multipage/forms.html#the-fieldset-element) containing a [HTML select element](https://html.spec.whatwg.org/multipage/forms.html#the-select-element) and a group of [HTML button elements](https://html.spec.whatwg.org/multipage/forms.html#the-button-element). It outputs [[non-phrasing content|WComponent content models#components-which-require-phrasing-content]]] and [[interactive form-bound controls|WComponent content models#components-which-must-not-include-interactive-controls]] and therefore must not be placed in any context which forbids these content categories.

When in a read-only state the WShuffler outputs a [HTML ul element](https://html.spec.whatwg.org/multipage/semantics.html#the-ul-element) with a [li element](https://html.spec.whatwg.org/multipage/semantics.html#the-li-element) for each option. **TODO** since the purpose of WShuffler is to set a user-defined order then the read-only output _should_ be an ol element (see [#972](https://github.com/BorderTech/wcomponents/issues/972)).

## UI Properties

The following are the properties of WShuffler which are available for manipulation within an application and which have a UI or interaction consequence.

### The rows property

This property specifies the number of rows to show in the select. It is an optional property with no default value. If this property is not set then WShufflers's height will be determined by the theme and defaults to 8em to be similar to the height of the set of buttons.

![A WShuffler with rows set to 7](img/WShuffler-size.png)

### The disabled property

A WShuffler may be disabled on page load. When disabled the WShuffler will not respond to user input or interaction. This property may be used in conjunction with [[WSubordinateControl]] controls to enable or disable content without making another server call.

![A diabled WShuffler](img/WShuffler-disabled.png)

### The hidden property

A WShuffler may be hidden on page load. When hidden the WShuffler is not available to any compliant user agent. It is present in the source and is not obscured in any way. This property is determined by a [[WSubordinateControl]]. When a WShuffler is hidden a [[WLabel]] associated with it is also hidden.

### The readOnly property

The `readOnly` property changes the output rendering of the WShuffler so that it appears as a appears as text output of the list of options available to the control. The control is not able to be interacted with by the user and does not return any value back to the application.

A WShuffler in a readOnly state may be the target of a [[WSubordinateControl]] or [[WAjaxControl]]. If it is the target of an AJAX action its state may be changed to remove the `readOnly` setting.

![A read-only WShuffler](img/WShuffler-ro.png)

### The toolTip property

See [[toolTip|WComponents toolTip property]]. This property may be used to create an accessible label equivalent for the component if the application design precludes the presentation of a visible label.

## Related components

  - [[WMultiSelectPair]]
  - [[WComponent form controls]]

## Further information

  - [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WShuffler.html);
  - [[List of WComponents]].
