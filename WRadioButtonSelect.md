WRadioButtonSelect is a component for creating a set of related radio buttons based on a list of options. The radio buttons then form a single selection component. The individual radio buttons in the set are generated from options. WRadioButtonSelect does not allow for [[implicit null selection|WComponents null selection]].

## Contents

<!-- TOC depthFrom:2 depthTo:4 withLinks:1 updateOnSave:1 orderedList:0 -->

- [Contents](#contents)
- [Why use WRadioButtonSelect](#why-use-wradiobuttonselect)
- [Accessibility](#accessibility)
	- [Labeling a WRadioButtonSelect](#labeling-a-wradiobuttonselect)
	- [Access Keys](#access-keys)
- [Appearance](#appearance)
- [Creating a WRadioButtonSelect](#creating-a-wradiobuttonselect)
- [HTML output](#html-output)
- [Default selection](#default-selection)
- [Compared with RadioButtonGroup](#compared-with-radiobuttongroup)
- [UI Properties](#ui-properties)
	- [The layout property](#the-layout-property)
	- [The layoutColumnCount property](#the-layoutcolumncount-property)
	- [The frameless property](#the-frameless-property)
	- [The disabled property](#the-disabled-property)
	- [The hidden property](#the-hidden-property)
	- [The readOnly property](#the-readonly-property)
	- [The toolTip property](#the-tooltip-property)
	- [The required property](#the-required-property)
- [Responsive design](#responsive-design)
- [Related components](#related-components)
- [Alternative single select components](#alternative-single-select-components)
- [Further information](#further-information)

<!-- /TOC -->

## Why use WRadioButtonSelect

WRadioButtonSelect is most useful for choosing `1` of `n` options where `n` is quite small (a rough rule of thumb would be below 10 but this may be increased if using a [columnar layout](#the-layout-property)).

WRadioButtonSelect is not optimal for scenarios where the number of choices is large. In this case it may be better to use [[WSingleSelect]] or [[WDropdown]]. WRadioButtonSelect does not allow the options to be sub-divided into groups. If this is required then [[WSingleSelect]], [[WDropdown]] or [[WTree]] should be used.

## Accessibility

Each option in a WRadioButtonSelect must be a string which indicates the option being selected to the user. This means the options' values **must** be understandable such as "apple", "banana", "cumquat" rather than representational of application data such as `0`, `1`, `2`.

### Labeling a WRadioButtonSelect

The WRadioButtonSelect, if not read-only, must itself be labelled. This represents the "question" to which the options represent possible "answers". This may be done using:

  -  [[WLabel]] or by using the WRadioButtonSelect in a [[WField]] (preferred) this is required if the label must be visible in the UI; or
  -  using the [[toolTip|WComponents toolTip property]] property if the label does not have to be visible in the UI; or
  -  using the [[accessibleText|WComponents accessibleText property]] property.

If the WRadioButtonSelect has a visible label and _is not_ in a [[WField]] then the [[WLabel]] should be added to the UI **immediately before or above** the WRadioButtonSelect.

A WRadioButtonSelect which is _not_ appropriately labelled may display an [[unlabelled control warning|unlabelled inputs]].

``` java
WCheckBoxSelect rbSelect = new WRadioButtonSelect();
WLabel rbSelectLabel = new WLabel("Select something", rbSelect);
// ...
add(rbSelectLabel);
add(rbSelect);
```

A label for a WRadioButtonSelect is implemented as a [HTML legend element](https://html.spec.whatwg.org/multipage/forms.html#the-legend-element) immediate child of the WRadioButtonSelect's fieldset. This legend is always rendered out of viewport. If the WRadioButtonSelect is associated with a [[WLabel]] (including by being added to a [[WField]]) then the content of the label is also output in-situ as a [HTML span element](https://html.spec.whatwg.org/multipage/semantics.html#the-span-element). This span is then marked as `aria-hidden="true"` to prevent double reading in PC mode but has scripted helpers to ensure it behaves in a manner equivalent to a legend (for access key support) and a label (for mouse users).

This arrangement allows the use of semantically correct and specification compliant grouping using a fieldset as well as design and usability consistency for complex UIs where a compound control such as a WRadioButtonSelect is arranged in a layout which also includes simple form controls and their labels.

Where a WRadioButtonSelect has its [[toolTip|WComponents toolTip property]] property set but is not associated with a [[WLabel]] the content of the [[toolTip|WComponents toolTip property]] is placed in the legend and rendered out of viewport.

### Access Keys

A [[WLabel]] for a WRadioButtonSelect may be given an [[access key|Using access keys]] to provide rapid keyboard access.

## Appearance

WRadioButtonSelect will render a group of radio buttons and their labels. The actual appearance of the radio buttons is platform and (to a less extent) browser dependent. The arrangement of radio buttons is determined by [the layout property](#the-layout-property). The group of radio buttons are wrapped in a fieldset element. The fieldset border can be turned on and off using [the frameless property](#the-frameless-property).

The illustration below shows a typical output on OS X.

![WRadioButtonSelect](img/WRadioButtonSelect.png)

Other variations on the appearance are illustrated along with the UI property which changes the appearance.

## Creating a WRadioButtonSelect

WRadioButtonSelect may be instantiated using an Object Array, a table Object or a List. After instantiation the options may be added as a List or Object Array.

``` java
// a WRadioButtonSelect with no options
WRadioButtonSelect rbSelect = new WRadioButtonSelect();

// given a list<?> options
rbSelect = new WRadioButtonSelect(options);

// or given an Object[] optionArray
rbSelect = new WRadioButtonSelect(optionArray);

// or using a lookupTable table
rbSelect = new WRadioButtonSelect(table);
```

The output of the WRadioButtonSelect limits each option to a simple String which is XML escaped. The options are used to report what values were selected by the user and to produce the label for each individual radio button. The options may not contain markup. If your UI has a requirement for labels which contain HTML markup (for example to add an image) then a group of [[WRadioButton]] components should be used wrapped in a [[WFieldSet]] (see [compared with RadioButtonGroup](#compared-with-radiobuttongroup) below).

## HTML output

WRadioButtonSelect is a [[compound form control|WComponent form controls#wcomponents-which-output-complex-form-controls]], therefore it outputs a [HTML fieldset element](https://html.spec.whatwg.org/multipage/forms.html#the-fieldset-element). The arrangement of the radio buttons within the fieldset is determined by [the layout property](#the-layout-property) and (optionally) [the layoutColumnCount property](#the-layoutcolumncount-property).

WRadioButtonSelect outputs non-phrasing content and form-related interactive content and must not be used in any context which forbids these content categories.

When in read-only mode the WRadioButtonSelect will output a HTML span element containing the selected option's label output. Unlike [[WRadioButton]] no graphic marker is used to indicate the selected state of read-only option. This is because only the selected option is output and the label for each radio button is inextricably linked with the radio button and cannot appear without its label string.

## Default selection

The interaction model for a set of radio buttons makes it extremely problematic to specify a WRadioButtonSelect with no default selection. Please consult the [[documentation on implicit null selection|WComponents null selection]] for the conditions which a WRadioButtonSelect must comply with before it may be specified to have no default selection.

## Compared with RadioButtonGroup

WRadioButtonSelect is the preferred tool for creating a single coherent set of radio button controls. The output of a WRadioButtonSelect will always form a single block in the UI. In addition the options used to create the individual radio buttons and their labels are limited to string values.

These two restrictions mean that sometimes it is necessary to use a group of [[WRadioButton]] components instead of a WRadioButtonSelect. Some situations where you may need to do this are:

  - the radio buttons are dispersed in the UI **note**, however, that this will cause usability and accessibility issues which need to be carefully managed;
  - individual radio buttons in the group need to be hidden or disabled;
  - the label for one or more radio buttons must contain other than text content, such as an image or an abbreviation.

## UI Properties

The following are the properties of WRadioButtonSelect which are available for manipulation within an application and which have a UI consequence.

### The layout property

This property determines the manner in which the radio buttons are laid out. Supported options are:

  - `FLAT` in which the options are laid out horizontally

  ![A flat WRadioButtonSelect](img/WRadioButtonSelect-flat.png)
  - `STACKED` in which the options are laid out vertically

  ![A stacked WRadioButtonSelect](img/WRadioButtonSelect.png)

  - `COLUMN` in which the options are laid out in one or more columns according to the layoutColumnCount property.

  ![A columnar WRadioButtonSelect](img/WRadioButtonSelect-columns.png)

This property is required and will default to `STACKED`. The property is set using the Java method `setButtonLayout(WRadioButtonSelect.Layout)`.

``` java
WRadioButtonSelect rbSelect = new WRadioButtonSelect();
// to set Layout.FLAT
rbSelect.setButtonLayout(WRadioButtonSelect.Layout.FLAT);
```

### The layoutColumnCount property

This property is used to split the radio buttons into groups and arrange them in this many columns if `layout` is `COLUMN`. The number of options in each column is the ceiling of the number of options divided by the number of columns. If the number of options is not a multiple of the number of columns then the last column will have fewer options than the other columns.

If this property is not specified then the check boxes will be arranged in a single column. The property is set using the Java method `setButtonColumns(int)` and will apply only if the [layout](#the-layout-property) is set to `COLUMN`

![A columnar WRadioButtonSelect with three columns](img/WRadioButtonSelect-columns.png)

### The frameless property

This property is used to remove the default border and styling from the fieldset which holds the radio buttons. This is commonly used if the WRadioButtonSelect is added to a [[WFieldLayout]].

``` java
WRadioButtonSelect rbSelect = new WRadioButtonSelect();
// to set frameless
rbSelect.setFrameless(true);
```

  - A WRadioButtonSelect with a frame

  ![A framed WRadioButtonSelect](img/WRadioButtonSelect-frame.png)
  - A frameless WRadioButtonSelect

  ![A frameless WRadioButtonSelect](img/WRadioButtonSelect-frameless.png)

### The disabled property

A WRadioButtonSelect may be disabled on page load. When disabled the WRadioButtonSelect will not respond to user input or interaction and all radio buttons will be disabled.

This property may be used in conjunction with [[WSubordinateControl]] controls to enable or disable content without making another server call. When a WRadioButtonSelect is enabled all of its radio buttons are enabled.

A WRadioButtonSelect should not be output in a disabled state if the intent is to not allow the user to enable the control through the use of a [[WSubordinateControl]]. In this case it is more appropriate to use the [`readOnly` property](#the-readonly-property).

![A disabled WRadioButtonSelect](img/WRadioButtonSelect-disabled.png)

### The hidden property

A WRadioButtonSelect may be hidden on page load. When hidden the WRadioButtonSelect is not available to any compliant user agent. It is present in the source and is not obscured in any way. This property is determined by a [[WSubordinateControl]]. When a WRadioButtonSelect is hidden a [[WLabel]] associated with it is also hidden.

### The readOnly property

The `readOnly` property changes the output rendering of the WRadioButtonSelect so that it appears as a text representation of the control. The control is not able to be interacted with by the user and does not return any value back to the application. Only the selected option, according to the last submitted state of the control, is output in `readOnly` mode.

A WRadioButtonSelect in a `readOnly` state may be the target of a [[WSubordinateControl]] or [[WAjaxControl]]. If it is the target of an AJAX action its state may be changed to remove the readOnly setting.

In the following illustration the first WRadioButtonSelect has no selection and the second has a selection. Both are in the read-only state.

![Two read-only WRadioButtonSelects](img/WRadioButtonSelect-readonly.png)

### The toolTip property

See [[toolTip|WComponents toolTip property]].

### The required property

This property marks a WRadioButtonSelect as being a mandatory field in the UI. The [[WLabel]] for the component is also decorated with a visual indicator that the component is mandatory. When a WRadioButtonSelect is marked as mandatory all individual radio buttons are marked as mandatory. All current, conforming user agents will ensure that if any selected radio button in a set is selected then the `required` state is met. Mandatory indicates that exactly one option from the set must be selected.

``` java
// given WRadioButtonSelect rbSelect ...
rbSelect.setMandatory(true);
```

## Responsive design

If the [layout property](#the-layout-property) is `COLUMN`, when viewed on a narrow viewport the [layoutColumnCount property](#the-layoutcolumncount-property) is ignored and all radio button/label pairs are displayed in a single column.

## Related components

  - [[WRadioButton]]
  - [[WCheckBoxSelect]]
  - [[WComponent form controls]]

## Alternative single select components

  - [[WDropdown]]
  - [[WSingleSelect]]
  - [[WTree]]

## Further information

  - [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WRadioButtonSelect.html);
  - [[List of WComponents]].
