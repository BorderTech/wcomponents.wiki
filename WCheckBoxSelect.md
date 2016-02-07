WCheckBoxSelect is a component for creating a set of related [check boxes](https://html.spec.whatwg.org/multipage/forms.html#the-input-element) based on a list of options. The checkboxes then form a single multiple selection (0...n of n) component with support for [[implicit null selection|WComponents null selection]]. The individual check boxes in the set are generated from options.

## HTML output

WCheckBoxSelect outputs a [HTML fieldset element](https://html.spec.whatwg.org/multipage/forms.html#the-fieldset-element). The check boxes are then placed inside this fieldset in lists. The arrangement of the check boxes within the fieldset is determined by the layout and layoutColumnCount properties.

If the readOnly property is set `true` then  the WCheckBoxSelect will output HTML dependent upon the number of selected options.

* When the number of selected options is zero or one the WCheckBoxSelect will output a [HTML span element](https://html.spec.whatwg.org/multipage/semantics.html#the-span-element) which (if exactly one option is selected) will contain the text equivalent of the selected option.
* When the number of selected options is greater than one the WCheckBoxSelect will output a [HTML div element](https://html.spec.whatwg.org/multipage/semantics.html#the-div-element) containing one or more  [unordered lists](https://html.spec.whatwg.org/multipage/semantics.html#the-ul-element) of the selected options. In this case WCheckBoxSelect outputs non-phrasing content.

Unlike [[WCheckBox]] no graphic marker is used to indicate the selected state of the read-only options. This is because only the selected option(s) are output and the label for each check box is inextricably linked with the check box.

### Where WCheckBoxSelect may be used

WCheckBoxSelect outputs non-phrasing content and form-related interactive content and must not be used in any context which forbids these content categories: see [[WComponent content models]] and [[WComponent form controls]].

## Labeling a WCheckBoxSelect

All WCheckBoxSelects in a UI must be associated with a label. This may be done using:

* [[WLabel]] or by using the WCheckBoxSelect in a [[WField]] (preferred) this is required if the label must be visible in the
UI; or
* using the [[toolTip|UI components common properties#the-tooltip-property]] property if the label does not have to be visible in the UI.

### Accessibility and labelled WCheckBoxSelect

A label for a WCheckBoxSelect will always be included as a [HTML legend element](https://html.spec.whatwg.org/multipage/forms.html#the-legend-element) immediate child of the WCheckBoxSelect's fieldset. This legend is always rendered out of viewport. If the WCheckBoxSelect is associated with a [[WLabel]] (including by being added to a [[WField]]) then the content of the label is also output in-situ as a [HTML span element](https://html.spec.whatwg.org/multipage/semantics.html#the-span-element). This span is then marked as `aria-hidden="true"` to prevent double reading in PC mode but has scripted helpers to ensure it behaves in a manner equivalent to a legend (for access key support) and a label (for mouse users). This arrangement allows the use of semantically correct and specification compliant grouping using a fieldset as well as design and usability consistency for complex UIs where a compound control such as a WCheckBoxSelect is arranged in a layout which also includes simple form controls and their labels.

Where a WCheckBoxSelect has its [[toolTip|UI components common properties#the-tooltip-property]] property set but is not associated with a [[WLabel]] the content of the [[toolTip|UI components common properties#the-tooltip-property]] is placed in the legend and rendered out of viewport.

## UI-related Properties

The following are the properties of WCheckBoxSelect which are available for manipulation within an application and which have a UI consequence.

### The layout property

This property determines the manner in which the check boxes are laid out. Supported options are:

* `FLAT` in which the options are laid out horizontally;
* `STACKED` in which the options are laid out vertically;
* `COLUMN` in which the options are laid out in one or more columns as determined by the layoutColumnCount property.

This property is required and will default to `STACKED`.

### The layoutColumnCount property

This property is used to split the check boxes into sub-groups and arrange them in this many columns if layout is `COLUMN`. The number of options in each column is the ceiling of the number of options divided by the number of columns. If the number of options is not a multiple of the number of columns then the last column will have fewer options than the other columns.

If this property is not specified then the check boxes will be arranged in a single column.

### The frameless property

This property is used to remove the default border and styling from the fieldset which holds the check boxes. This is commonly used if the WCheckBoxSelect is added to a [[WFieldLayout]].

### The disabled property

A WCheckBoxSelect may be disabled on page load. When disabled the WCheckBoxSelect will not respond to user input or interaction and all check boxes will be disabled.

This property may be used in conjunction with [[WSubordinateControl]] controls to enable or disable content without making another server call.

### The hidden property

A WCheckBoxSelect may be hidden on page load. When hidden the WCheckBoxSelect is not available to any compliant user agent. It is present in the source and is not obscured in any way. This property is determined by a [[WSubordinateControl]]. When a WCheckBoxSelect is hidden any [[WLabel]] associated with it is also hidden.

### The readOnly property

The readOnly property changes the output rendering of the WCheckBoxSelect so that it appears as a text representation of the control. The control is not able to be interacted with by the user and does not return any value back to the application. Only those options which are selected according to the last submitted state of the control are output in readOnly mode.

A WCheckBoxSelect in a readOnly state may be the target of a [[WSubordinateControl]] or [[WAjaxControl]]. If it is the target of an AJAX action its state may be changed to remove the readOnly setting.

### The toolTip property

See [[toolTip|UI components common properties#the-tooltip-property]]. This property may be used to create an accessible label equivalent for the component if the application design precludes the presentation of a visible label.

### The required property

This property marks a WCheckBoxSelect as being a mandatory field in the UI. A [[WLabel]] associated with the component is also decorated with a visual indicator that the component is mandatory. When a WCheckBoxSelect is marked as mandatory ***no individual check box is mandatory***. Mandatory indicates that at least one option from the set must be selected.

### The min property

This property is an integer and is used to set a minimum number of options which should be selected if any selection is made. It should not be specified as 1; if the component must have a selection then the required property should be used, if the component is optional and the minimum number of selections, if any are made, is 1 then setting the min property is superfluous and merely adds unnecessary testing overhead. If this property is set then the minimum number of options which are to be selected should be indicated in the [[WLabel]] for the component.

#### `min` does not imply mandatory

Setting a min will not automatically make the component mandatory. The min is validated only if the user has made any selection. To make a component mandatory use the required property. These properties may be used in conjunction to enforce a required minimum selection by the user.

### The max property

This property is an integer and is used to set a maximum number of options which may be selected. Whilst undertaking selection the user may select more than max so long as no more than max is selected at the time of form submission. This allows a user to, for example, use a WSelectToggle to select all options then deselect those which are not required. This makes selection quicker if more than half of the available options are to be selected.

If this property is set then an indication of the maximum number of allowed selections should be given to the user within the associated [[WLabel]].

## Compared with a group of [[WCheckBox]] components

WCheckBoxSelect is the preferred tool for creating a single coherent set of check box controls. The output of a WCheckBoxSelect will always form a single block in the UI. In addition the options used to create the individual check boxes and their labels are limited to string values.

These two restrictions mean that sometimes it is necessary to use a group of WCheckBox components instead of a WCheckBoxSelect. Some situations where you may need to do this are:

* The check boxes are dispersed in the UI. Note, however, that this will cause usability and accessibility issues which need to be carefully managed; or
* individual check boxes in the group need to be hidden or disabled; or
* the label for one or more check boxes must contain something other than text content such as an [[image|WImage]] or an [[abbreviation|WAbbrText]].

## Related components

* [[WCheckBox]]
* [[WRadioButton]]
* [[WRadioButtonSelect]]
* [[WComponent form controls]]

## Alternative multi select components

* [[WMultiDropdown]]
* [[WMultiSelect|WSingleSelect]]
* [[WMultiSelectPair]]

## Further information

* [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WCheckBoxSelect.html);
* [SchemaDoc](https://bordertech.github.io/wcomponents/schema/checkBoxSelect_xsd.html);
* [[List of WComponents]].
