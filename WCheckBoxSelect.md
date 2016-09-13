WCheckBoxSelect is a component for creating a set of related [check boxes](https://html.spec.whatwg.org/multipage/forms.html#the-input-element) based on a list of options. The checkboxes then form a single multiple selection (0...n of n) component with support for [[implicit null selection|WComponents null selection]].

<!-- TOC depthFrom:2 depthTo:3 withLinks:1 updateOnSave:0 orderedList:0 -->

- [Creating a WCheckBoxSelect](#creating-a-wcheckboxselect)
- [Appearance](#appearance)
- [Why use WCheckBoxSelect](#why-use-wcheckboxselect)
- [HTML output](#html-output)
	- [Where WCheckBoxSelect may be used](#where-wcheckboxselect-may-be-used)
- [Accessibility](#accessibility)
	- [Labeling a WCheckBoxSelect](#labeling-a-wcheckboxselect)
	- [Selection constraints](#selection-constraints)
- [Compared with a group of WCheckBox components](#compared-with-a-group-of-wcheckbox-components)
- [UI-related Properties](#ui-related-properties)
	- [The layout property](#the-layout-property)
	- [The layoutColumnCount property](#the-layoutcolumncount-property)
	- [The frameless property](#the-frameless-property)
	- [The disabled property](#the-disabled-property)
	- [The hidden property](#the-hidden-property)
	- [The readOnly property](#the-readonly-property)
	- [The toolTip property](#the-tooltip-property)
	- [The required property](#the-required-property)
	- [The min property](#the-min-property)
	- [The max property](#the-max-property)
	- [The htmlClass property](#the-htmlclass-property)
- [Responsive design](#responsive-design)
- [Related components](#related-components)
- [Alternative multi selection components](#alternative-multi-selection-components)
- [Further information](#further-information)

<!-- /TOC -->

## Creating a WCheckBoxSelect
WCheckBoxSelect may be instantiated using an Object Array, a table Object or a List. After instantiation the options may be added as a List or Object Array.

``` java
// a WCheckBoxSelect with no options
WCheckBoxSelect cbSelect = new WCheckBoxSelect();

// given a list<?> options
cbSelect = new WCheckBoxSelect(options);

// or given an Object[] optionArray
cbSelect = new WCheckBoxSelect(optionArray);

// or using a lookupTable table
cbSelect = new WCheckBoxSelect(table);
```

The output of the WCheckBoxSelect limits each option to a simple String which is XML escaped. The options are used to report what values were selected by the user and to produce the label for each individual checkbox. The options may not contain markup. If your UI has a requirement for labels which contain HTML markup (for example to add an image) then a group of [[WCheckBox]] components should be used wrapped in a [[WFieldSet]] (see [compared with a group of WCheckBox components](#compared-with-a-group-of-wcheckbox-components) below).

## Appearance

WCheckBoxSelect will render a group of checkboxes and their labels. The actual appearance of the checkboxes is platform and (to a less extent) browser dependent. The arrangement of checkboxes is determined by [the layout property](#the-layout-property). The group of checkboxes are wrapped in a fieldset element. The fieldset border can be turned on and off using [the frameless property](#the-frameless-property).

The illustration below shows a typical output on OS X.

![WCheckBoxSelect](img/WCheckBoxSelect.png)

Other variations on the appearance are illustrated along with the UI property which changes the appearance.

## Why use WCheckBoxSelect

WCheckBoxSelect is most useful for choosing 0 to `n` of `n` options where `n` is quite small (a rough rule of thumb would be below 10 but this may be increased if using a [columnar layout](#the-layout-property)).

WCheckBoxSelect is not optimal for scenarios where the number of choices is large. In this case it may be better to use [[WMultiSelect|WSingleSelect]] or [[WMultiSelectPair]]. WCheckBoxSelect does not allow the options to be sub-divided into groups. If this is required then [[WMultiSelect|WSingleSelect]], [[WMultiSelectPair]] or [[WTree]] should be used.

If the common use case involves selecting more than half of the options then [[WSelectToggle]] is a useful addition.

## HTML output

WCheckBoxSelect is a [[compound form control|WComponent form controls#wcomponents-which-output-complex-form-controls]], therefore it outputs a [HTML fieldset element](https://html.spec.whatwg.org/multipage/forms.html#the-fieldset-element). The check boxes are then placed inside this fieldset. The arrangement of the check boxes within the fieldset is determined by the layout and layoutColumnCount properties.

If the readOnly property is set `true` then  the WCheckBoxSelect will output HTML dependent upon the number of selected options:

  -  when the number of selected options is zero or one the WCheckBoxSelect will output a [HTML span element](https://html.spec.whatwg.org/multipage/semantics.html#the-span-element) which (if exactly one option is selected) will contain the text equivalent of the selected option;
  -  when the number of selected options is greater than one the WCheckBoxSelect will output a [HTML div element](https://html.spec.whatwg.org/multipage/semantics.html#the-div-element) containing one or more  [unordered lists](https://html.spec.whatwg.org/multipage/semantics.html#the-ul-element) of the selected options and in this case WCheckBoxSelect outputs non-phrasing content.

Unlike [[WCheckBox]] no graphic marker is used to indicate the selected state of the read-only options. This is because only the selected option(s) are output and the label for each check box is inextricably linked with the check box.

### Where WCheckBoxSelect may be used

WCheckBoxSelect outputs non-phrasing content and form-related interactive content and must not be used in any context which forbids these content categories: see [[WComponent content models]] and [[WComponent form controls]].

## Accessibility

Each option in a WCheckBoxSelect must be a string which indicates the option being selected to the user. This means the options' values **must** be understandable such as "apple", "banana", "cumquat" rather than representational of application data such as `0`, `1`, `2`.

### Labeling a WCheckBoxSelect

The WCheckBoxSelect, if not read-only, must itself be labelled. This represents the "question" to which the options represent possible "answers". This may be done using:

  -  [[WLabel]] or by using the WCheckBoxSelect in a [[WField]] (preferred) this is required if the label must be visible in the UI; or
  -  using the [[toolTip|WComponents toolTip property]] property if the label does not have to be visible in the UI; or
  -  using the [[accessibleText|WComponents accessibleText property]] property.

If the WCheckBoxSelect has a visible label and _is not_ in a [[WField]] then the [[WLabel]] should be added to the UI **immediately before or above** the WCheckBoxSelect.

``` java
WCheckBoxSelect cbSelect = new WCheckBoxSelect();
WLabel cbSelectLabel = new WLabel("Select something", cbSelect);
// ...
add(cbSelectLabel);
add(cbSelect);
```

A label for a WCheckBoxSelect is implemented as a [HTML legend element](https://html.spec.whatwg.org/multipage/forms.html#the-legend-element) immediate child of the WCheckBoxSelect's fieldset. This legend is always rendered out of viewport. If the WCheckBoxSelect is associated with a [[WLabel]] (including by being added to a [[WField]]) then the content of the label is also output in-situ as a [HTML span element](https://html.spec.whatwg.org/multipage/semantics.html#the-span-element). This span is then marked as `aria-hidden="true"` to prevent double reading in PC mode but has scripted helpers to ensure it behaves in a manner equivalent to a legend (for access key support) and a label (for mouse users).

This arrangement allows the use of semantically correct and specification compliant grouping using a fieldset as well as design and usability consistency for complex UIs where a compound control such as a WCheckBoxSelect is arranged in a layout which also includes simple form controls and their labels. It is illustrated below.

![WCheckBoxSelect with a WLabel in a WFieldLayout](img/WCheckBoxSelect_fieldLayout.png)

Where a WCheckBoxSelect has its [[toolTip|WComponents toolTip property]] property set but is not associated with a [[WLabel]] the content of the [[toolTip|WComponents toolTip property]] is placed in the legend and rendered out of viewport.

A WCheckBoxSelect which is _not_ appropriately labelled may display an [[unlabelled control warning|unlabelled inputs]].

### Selection constraints
If the [`min` property](#the-min-property) or [`max` property](#the-max-property) are set then there **must** be an indication of these constraints somewhere in the UI and available to all users. The appropriate place for this information is in the [[WLabel]] hint.

If the control is [mandatory](#the-required-property) this indication is automatically generated within the legend element.

## Compared with a group of WCheckBox components
Groups of checkboxes may be created using [[WCheckBox]] rather than WCheckBoxSelect.

WCheckBoxSelect is the preferred tool for creating a single coherent set of checkbox controls. The output of a WCheckBoxSelect will always form a single block in the UI. In addition the options used to create the individual check boxes and their labels are limited to string values.

These two restrictions mean that sometimes it is necessary to use a group of [[WCheckBox]] components instead of a WCheckBoxSelect. Some situations where you may need to do this are:

  -  The check boxes are dispersed in the UI. Note, however, that this will cause usability and accessibility issues which need to be carefully managed; or
  -  individual check boxes in the group need to be hidden or disabled; or
  -  the label for one or more check boxes must contain something other than text content such as an [[image|WImage]] or an [[abbreviation|WAbbrText]].

## UI-related Properties

The following are the properties of WCheckBoxSelect which are available for manipulation within an application and which have a UI consequence.

### The layout property

This property determines the manner in which the check boxes are laid out. Supported options are:

  -  `FLAT` in which the options are laid out horizontally
  ![WCheckBoxSelect with layout FLAT](img/WCheckBoxSelect_flat.png)
  -  `STACKED` in which the options are laid out vertically (this is the default)
  ![WCheckBoxSelect with layout STACKED](img/WCheckBoxSelect.png)
  -  `COLUMN` in which the options are laid out in one or more columns as determined by the layoutColumnCount property
  ![WCheckBoxSelect with layout COLUMNS and columnCount 3](img/WCheckBoxSelect_columns.png)

This property is required and will default to `STACKED`.

The property is set using the Java method `setButtonLayout(WCheckBoxSelect.Layout)`.

``` java
WCheckBoxSelect cbSelect = new WCheckBoxSelect();
// to set Layout.FLAT
cbSelect.setButtonLayout(WCheckBoxSelect.Layout.FLAT);
```

### The layoutColumnCount property

This property is used to split the check boxes into sub-groups and arrange them in this many columns if [`layout`](#the-layout-property) is `COLUMN`. The number of options in each column is the ceiling of the number of options divided by the number of columns. If the number of options is not a multiple of the number of columns then the last column will have fewer options than the other columns.

If this property is not specified then the check boxes will be arranged in a single column. The property is set using the Java method `setButtonColumns(int)` and will apply only if the [layout](#the-layout-property) is set to `COLUMN`.

### The frameless property
This property is used to remove the default border and styling from the fieldset which holds the check boxes. This is commonly used if the WCheckBoxSelect is added to a [[WFieldLayout]].

![WCheckBoxSelect with frameless](img/WCheckBoxSelect_frameless.png)

The frameless property is useful when the WCheckBoxSelect is added to a [[WFieldLayout]] as shown below where the second example has the frameless property set true.

``` java
WCheckBoxSelect cbSelect = new WCheckBoxSelect();
// to set frameless
cbSelect.setFrameless(true);
```

![WCheckBoxSelect with a WLabel in a WFieldLayout](img/WCheckBoxSelect_fieldLayout_frame.png)
![Frameless WCheckBoxSelect with a WLabel in a WFieldLayout](img/WCheckBoxSelect_fieldLayout.png)

### The disabled property
A WCheckBoxSelect may be disabled on page load. When disabled the WCheckBoxSelect will not respond to user input or interaction and all check boxes will be disabled. This property does not apply if the [`readOnly` property](#the-readonly-property) is `true`.

The selected state of all check boxes in this case is the same as if they were all unchecked. This is important: a disabled check box **is not checked**.

This property may be used in conjunction with [[WSubordinateControl]] controls to enable or disable content without making another server call. If the control is disabled/enabled by a [[WSubordinateControl]] then there is no need to explicitly disable the control: the state will be calculated by the [[WSubordinateControl]]'s rules.

A WCheckBoxSelect should not be output in a disabled state if the intent is to not allow the user to enable the control through the use of a [[WSubordinateControl]]. In this case it is more appropriate to use the [`readOnly` property](#the-readonly-property).

#### UI designer note
A disabled check box has no rational checked state: a checked, disabled check box is the same as an unchecked disabled check box and **both** will be considered unchecked.

### The hidden property
A WCheckBoxSelect may be hidden on page load. When hidden the WCheckBoxSelect is not available to any compliant user agent. It is present in the source and is not obscured in any way. This property is determined by a [[WSubordinateControl]]. When a WCheckBoxSelect is hidden any [[WLabel]] associated with it is also hidden.

### The readOnly property

The readOnly property changes the output rendering of the WCheckBoxSelect so that it appears as a text representation of the control. The control is not able to be interacted with by the user and does not return any value back to the application. Only those options which are selected according to the last submitted state of the control are output in readOnly mode.

  -  A WCheckBoxSelect in the read only state with many selected options:
  ![WCheckBoxSelect in the read only state with many selected options](img/WCheckBoxSelect_readOnly.png)
  -  A WCheckBoxSelect in the read only state with the same options but only one selected option:
  ![WCheckBoxSelect in the read only state with one selected option](img/WCheckBoxSelect_readOnly_oneSelection.png)
  -  A WCheckBoxSelect in the read only state with the same options but no selected option:
  ![WCheckBoxSelect in the read only state with no selected options](img/WCheckBoxSelect_readOnly_noSelection.png)
  -  A WCheckBoxSelect in the read only state with many selected options and column layout:
  ![WCheckBoxSelect in the read only state with many selected options and column layout](img/WCheckBoxSelect_readOnly_columns.png)

A WCheckBoxSelect in a readOnly state may be the target of a [[WSubordinateControl]] or [[WAjaxControl]]. If it is the target of an AJAX action its state may be changed to remove the readOnly setting.

### The toolTip property

See [[toolTip|WComponents toolTip property]]. This property may be used to create an accessible label equivalent for the component if the application design precludes the presentation of a visible label.

### The required property

This property marks a WCheckBoxSelect as being a mandatory field in the UI and is set using `setMandatory(boolean)` or by a [[WSubordinateControl]]. A [[WLabel]] associated with the component is also decorated with a visual indicator that the component is mandatory. When a WCheckBoxSelect is marked as mandatory ***no individual check box is mandatory***. Mandatory indicates that at least one option from the set must be selected. This property does not apply if the [`readOnly` property](#the-readonly-property) is `true`.

``` java
// given WCheckBoxSelect cbSelect ...
cbSelect.setMandatory(true);
```

The mandatory state of a control may be set by a [[WSubordinateControl]] in which case there is no need to explicitly set the mandatory state on the control.

### The min property

This property is an integer and is used to set a minimum number of options which should be selected if any selection is made. It should not be specified as 1; if the component must have a selection then the required property should be used, if the component is optional and the minimum number of selections, if any are made, is 1 then setting the min property is superfluous and merely adds unnecessary testing overhead. If this property is set then the minimum number of options which are to be selected should be indicated in the [[WLabel]] for the component. This property does not apply if the [`readOnly` property](#the-readonly-property) is `true`.

#### `min` does not imply mandatory
Setting a min will not automatically make the component mandatory. The min is validated only if the user has made any selection. To make a component mandatory use the required property. These properties may be used in conjunction to enforce a required minimum selection by the user.

### The max property
This property is an integer and is used to set a maximum number of options which may be selected. Whilst undertaking selection the user may select more than max so long as no more than max is selected at the time of form submission. This allows a user to, for example, use a WSelectToggle to select all options then deselect those which are not required. This makes selection quicker if more than half of the available options are to be selected. This property does not apply if the [`readOnly` property](#the-readonly-property) is `true`.

If this property is set then an indication of the maximum number of allowed selections should be given to the user within the associated [[WLabel]].

### The htmlClass property
This property allows one or more values to be added to the component's fieldset element (or wrapper element if in a read-only state). This can be used for fine-grain styling of specific components but should be used with care. For more information see [[WComponents HTML class property]].

``` java
WCheckBoxSelect cbSelect = new WCheckBoxSelect();
// to set class attribute values on the HTML output
cbSelect.setHtmlClass("myMagicClass anotherMagicClass");
```

``` java
// How to set three columns.
WCheckBoxSelect cbSelect = new WCheckBoxSelect();
// to set Layout.COLUMN
cbSelect.setButtonLayout(WCheckBoxSelect.Layout.COLUMN);
// set the number of columns we want
cbSelect.setButtonColumns(3);
```
![WCheckBoxSelect with layout COLUMNS and columnCount 3](img/WCheckBoxSelect_columns.png)

## Responsive design

If the [layout property](#the-layout-property) is `COLUMN`, when viewed on a narrow viewport the [layoutColumnCount property](#the-layoutcolumncount-property) is ignored and all checkbox/label pairs are displayed in a single column.

## Related components

  -  [[WCheckBox]]
  -  [[WRadioButton]]
  -  [[WRadioButtonSelect]]
  -  [[WComponent form controls]]

## Alternative multi selection components

  -  [[WMultiDropdown]]
  -  [[WMultiSelect|WSingleSelect]]
  -  [[WMultiSelectPair]]
  -  [[WTree]]

## Further information

  -  [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WCheckBoxSelect.html);
  -  [SchemaDoc](https://bordertech.github.io/wcomponents/schema/checkBoxSelect_xsd.html);
  -  [[Responsive design]];
  -  [[List of WComponents]].
