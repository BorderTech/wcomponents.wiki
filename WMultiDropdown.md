WMultiDropdown is a component for creating a multi-select tool from a sequence of single-select dropdowns (using [HTML select elements](https://html.spec.whatwg.org/multipage/forms.html#the-select-element)). WMultiDropdown does not support [[implicit null selection|WComponents null selection]]. If a null option is a valid selection then it must be explicitly added to the Selectable Options.

<!-- TOC depthFrom:2 depthTo:3 withLinks:1 updateOnSave:0 orderedList:0 -->

  -  [Sample appearance](#sample-appearance)
  -  [Why use WMultiDropdown](#why-use-wmultidropdown)
  -  [Labeling a WMultiDropdown](#labeling-a-wmultidropdown)
  -  [Performance](#performance)
  -  [HTML output](#html-output)
  -  [UI Properties](#ui-properties)
    - [The min property](#the-min-property)
    - [The max property](#the-max-property)
    - [The disabled property](#the-disabled-property)
    - [The hidden property](#the-hidden-property)
    - [The readOnly property](#the-readonly-property)
    - [The toolTip property](#the-tooltip-property)
    - [The required property](#the-required-property)
  -  [Related components](#related-components)
    - [Alternative multi selection components](#alternative-multi-selection-components)
  -  [Further information](#further-information)

<!-- /TOC -->

## Sample appearance

WMultiDropdown looks like a normal select element followed by a button to add another option. When more than one option is selected the appearance is a vertical list of select elements and all but the first are followed by a button to remove the selection.

![Sample WMultiDropdown](img/WMultiDropdown.png)

## Why use WMultiDropdown

WMultiDropdown exists for backwards compatibility and is not recommended for continued use. It has the following failings:

  1. it applies a custom interaction paradigm to undertake a task for which there are existing commonly used tools;
  2. it requires users to undertake several processes to undertake a single multiple-selection task;
  3. it does not prevent multiple selection of the same option;
  4. unlike other multi-select tools it does not allow for no selection;
  5. it occupies a lot of screen space and does not scale well on small viewports.

It is recommended that:

  - [[WMultiSelect|WSingleSelect]] is used for multiple selection from a list where the common use case is to select a small number of options or to make selections from a small list;
  - [[WCheckBoxSelect]] is used for making selections from a small number of options;
  - [[WMultiSelectPair]] is used for making selections from a list where the expected use case is to select many options from a large list.

## Labeling a WMultiDropdown

All WMultiDropdown in a UI must be associated with a label. This may be done using:

  -  [[WLabel]] (preferred) this is required if the label must be visible in the UI; or
  -  using the [[toolTip|WComponents toolTip property]] property if the label does not have to be visible in the UI; or
  -  using the [[accessibleText|WComponents accessibleText property]] property of WMultiDropdown.

When designing a UI containing a WMultiDropdown the [[WLabel]] **must** be placed immediately **above** the control unless the control is in a [[WFieldLayout]] with layout `FLAT` in which case it should be immediately **before** the control.

A WMultiDropdown which is _not_ appropriately labelled may display an [[unlabelled control warning|unlabelled inputs]].

## Performance

The performance of WMultiDropdown can be significantly improved by specifying that the options be supplied using a [[caching data list|DataLists]].

## HTML output

WMultiDropdown outputs a [HTML fieldset element](https://html.spec.whatwg.org/multipage/forms.html#the-fieldset-element). The [select elements](https://html.spec.whatwg.org/multipage/forms.html#the-select-element) are then placed inside this fieldset. WMultiDropdown outputs non-phrasing content and form-related interactive content and must not be used in any context which forbids these content categories. The [[WLabel]] (or content of the [`toolTip` property](#the-tooltip-property)) for a WMultiDropdown is output as the fieldset's [legend element](https://html.spec.whatwg.org/multipage/forms.html#the-legend-element).


When in read-only mode WMultiDropdown outputs non-phrasing content.

## UI Properties

The following are the properties of WMultiDropdown which are available for manipulation within an application and which have a UI or interaction consequence.

### The min property

This property is an integer and is used to set a minimum number of unique options which should be selected. It should not be specified as 1; if the component must have a selection then the [`required` property](#the-required-property) should be used, if the component is optional and the minimum number of selections, if any are made, is 1 then setting the min property is superfluous and merely adds unnecessary testing overhead. If this property is set then the minimum number of options which are to be selected must be indicated in the [[WLabel]] for the component.

#### min does not imply mandatory

Setting a `min` will not automatically make the component mandatory. The `min` is validated only if the user has made any selection. To make a component mandatory use the [`required` property](#the-required-property). These properties may be used in conjunction to enforce a required minimum selection by the user.

### The max property

This property is an integer and is used to set a maximum number of options which may be selected. If this property is set then an indication of the maximum number of allowed selections should be given to the user within the associated [[WLabel]].

### The disabled property

A WMultiDropdown may be disabled on page load. When disabled the WMultiDropdown will not respond to user input or interaction and all dropdowns will be disabled. This property may be used in conjunction with [[WSubordinateControl]] controls to enable or disable content without making another server call.

![Sample disabled WMultiDropdown](img/WMultiDropdown-disabled.png)

### The hidden property

A WMultiDropdown may be hidden on page load. When hidden the WMultiDropdown is not available to any compliant user agent. It is present in the source and is not obscured in any way. This property is determined by a [[WSubordinateControl]]. When a WMultiDropdown is hidden a [[WLabel]] associated with it is also hidden.

### The readOnly property

The `readOnly` property changes the output rendering of the WMultiDropdown so that it appears as a text representation of the control. The control is not able to be interacted with by the user and does not return any value back to the application. Only those options which are selected according to the last submitted state of the control are output in `readOnly` mode.

A WMultiDropdown in a readOnly state may be the target of a [[WSubordinateControl]] or [[WAjaxControl]]. If it is the target of an AJAX action its state may be changed to remove the readOnly setting.

![Sample read-only WMultiDropdown](img/WMultiDropdown-readonly.png)

### The toolTip property

See [[toolTip|WComponents toolTip property]]. This property may be used to create an accessible label equivalent for the component if the application design precludes the presentation of a visible label.

### The required property

This property marks a WMultiDropdown as being a mandatory field in the UI. Mandatory indicates that at least one option must be selected. The [[WLabel]] for the component is also decorated with a visual indicator that the component is mandatory as a secondary indicator.

## Related components

  - [[WDropdown]]
  - [[WMultiTextField]]
  - [[WComponent form controls]]

### Alternative multi selection components

  - [[WCheckBoxSelect]]
  - [[WMultiSelect|WSingleSelect]]
  - [[WMultiSelectPair]]
  - [[WTree]]

## Further information

  - [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WMultiDropdown.html);
  - [SchemaDoc](https://bordertech.github.io/wcomponents/schema/multiDropdown_xsd.html);
  - [[List of WComponents]].
