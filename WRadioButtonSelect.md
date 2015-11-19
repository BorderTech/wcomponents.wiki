WRadioButtonSelect is a component for creating a set of related radio buttons based on a list of options. The radio buttons then form a single selection component. The individual radio buttons in the set are generated from options. WRadioButtonSelect does not allow for [[implicit null selection|WComponents null selection]].

## HTML output

WRadioButtonSelect outputs a HTML fieldset element. The arrangement of the radio buttons within the fieldset is determined by the `layout` and (optionally) `layoutColumnCount` properties.

WRadioButtonSelect outputs non-phrasing content and form-related interactive content and must not be used in any context which forbids these content categories.

When in read-only mode the WRadioButtonSelect will output a HTML span element containing the selected option's label output. Unlike [[WRadioButton]] no graphic marker is used to indicate the selected state of read-only option. This is because only the selected option is output and the label for each radio button is inextricably linked with the radio button and cannot appear without its label string.

## Default selection

The interaction model for a set of radio buttons makes it extremely problematic to specify a WRadioButtonSelect with no default selection. Please consult the documentation on implicit null selection for the conditions which a WRadioButtonSelect must comply with before it may be specified to have no default selection.

## Labeling a WRadioButtonSelect

All WRadioButtonSelect in a UI must be associated with a label. This may be done using:

* [[WLabel]] (preferred) this is required if the label must be visible in the UI; or
* using the `toolTip` property if the label does not have to be visible in the UI.

## Compared with a group of WRadioButton components

WRadioButtonSelect is the preferred tool for creating a single coherent set of radio button controls. The output of a WRadioButtonSelect will always form a single block in the UI. In addition the options used to create the individual radio buttons and their labels are limited to string values.

These two restrictions mean that sometimes it is necessary to use a group of [[WRadioButton]] components instead of a WRadioButtonSelect. Some situations where you may need to do this are:

* the radio buttons are dispersed in the UI **note**, however, that this will cause usability and accessibility issues which need to be carefully managed;
* individual radio buttons in the group need to be hidden or disabled;
* the label for one or more radio buttons must contain other than text content, such as an image or an abbreviation.


## UI Properties

The following are the properties of WRadioButtonSelect which are available for manipulation within an application and which have a UI consequence.

### The layout property

This property determines the manner in which the radio buttons are laid out. Supported options are:

* `FLAT` in which the options are laid out horizontally
* `STACKED` in which the options are laid out vertically
* `COLUMN` in which the options are laid out in one or more columns according to the layoutColumnCount property.

This property is required and will default to `STACKED`. If your UI design requires the radio buttons to be laid out horizontally then the layout `FLAT` must be specified in each instance.

### The layoutColumnCount property

This property is used to split the radio buttons into groups and arrange them in this many columns if `layout` is `COLUMN`. The number of options in each column is the ceiling of the number of options divided by the number of columns. If the number of options is not a multiple of the number of columns then the last column will have fewer options than the other columns.

If this property is not specified then the radio buttons will be arranged in a single column.

### The frameless property
This property is used to remove the default border and styling from the fieldset which holds the radio buttons. This is commonly used if the WRadioButtonSelect is added to a [[WFieldLayout]].

### The disabled property

A WRadioButtonSelect may be disabled on page load. When disabled the WRadioButtonSelect will not respond to user input or interaction and all radio buttons will be disabled.

This property may be used in conjunction with [[WSubordinateControl]] controls to enable or disable content without making another server call. When a WRadioButtonSelect is enabled all of its radio buttons are enabled.

### The hidden property

A WRadioButtonSelect may be hidden on page load. When hidden the WRadioButtonSelect is not available to any compliant user agent. It is present in the source and is not obscured in any way. This property is determined by a [[WSubordinateControl]]. When a WRadioButtonSelect is hidden a [[WLabel]] associated with it is also hidden.

### The readOnly property

The `readOnly` property changes the output rendering of the WRadioButtonSelect so that it appears as a text representation of the control. The control is not able to be interacted with by the user and does not return any value back to the application. Only the selected option, according to the last submitted state of the control, is output in `readOnly` mode.

A WRadioButtonSelect in a `readOnly` state may be the target of a [[WSubordinateControl]] or [[WAjaxControl]]. If it is the target of an AJAX action its state may be changed to remove the readOnly setting.

### The toolTip property

The `toolTip` property is an optional piece of text which can be used to provide a title attribute to the WRadioButtonSelect's output element. This is then exposed in some user agents as a hover-effect "tool tip".

### The required property

This property marks a WRadioButtonSelect as being a mandatory field in the UI. The [[WLabel]] for the component is also decorated with a visual indicator that the component is mandatory. When a WRadioButtonSelect is marked as mandatory all individual radio buttons are marked as mandatory. All current, conforming user agents will ensure that if any selected radio button in a set is selected then the `required` state is met. Mandatory indicates that exactly one option from the set must be selected.

## Related components

* [[WRadioButton]]
* [[WCheckBoxSelect]]
* [[WComponent form controls]]

## Alternative single select components

* [[WDropdown]]
* [[WSingleSelect]]

## Further information

* [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WRadioButtonSelect.html);
* [SchemaDoc](https://bordertech.github.io/wcomponents/schema/radioButtonSelect_xsd.html);
* [[List of WComponents]].
