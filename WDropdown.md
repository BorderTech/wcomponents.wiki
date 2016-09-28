WDropdown is a component used to make a space-limited (usually single line) single-select component. WDropdown does not support [[implicit null selection|WComponents null selection]]. If your application requires a null selection to be returned from WDropdown you must provide an explicit null option.

WDropdown _may_ be used to create combo-boxes but this is better implemented using [[WTextField]] with [[WSuggestions]].

<!-- TOC depthFrom:2 depthTo:3 withLinks:1 updateOnSave:0 orderedList:0 -->

- [Accessibility](#accessibility)
	- [Custom combobox control](#custom-combobox-control)
	- [Read-only](#read-only)
	- [Labeling a WDropdown](#labeling-a-wdropdown)
	- [Access Keys](#access-keys)
- [Sample screen captures](#sample-screen-captures)
- [Performance optimisation](#performance-optimisation)
- [No selection](#no-selection)
- [UI properties](#ui-properties)
	- [The type property](#the-type-property)
	- [The optionWidth property](#the-optionwidth-property)
	- [The disabled property](#the-disabled-property)
	- [The hidden property](#the-hidden-property)
	- [The required property](#the-required-property)
	- [The readOnly property](#the-readonly-property)
	- [The toolTip property](#the-tooltip-property)
	- [Default focus](#default-focus)
	- [The htmlClass property](#the-htmlclass-property)
- [The size of a WDropdown](#the-size-of-a-wdropdown)
- [SubmitOnChange](#submitonchange)
- [Related components](#related-components)
	- [Alternate single selection components](#alternate-single-selection-components)
- [Further information](#further-information)

<!-- /TOC -->

## Accessibility

When in an interactive mode WDropdown will use the browser's native select unless the [type property](#the-type-property) is `COMBO`. When not in a [read-only mode](#the-readonly-property) the WDropdown **must** be labelled (see [below](#labeling-a-wdropdown)).

### Custom combobox control

If the [type property](#the-type-property) is `COMBO` a custom control set is provided which is completely keyboard driveable and implemented in accordance with [WAI-ARIA guidelines](http://www.w3.org/TR/wai-aria-practices/#combobox).

### Read-only

When [read-only](#the-readonly-property) the WDropdown's selected option is output in a [HTML span element](https://html.spec.whatwg.org/multipage/semantics.html#the-span-element).

### Labeling a WDropdown

All WDropdowns in a UI must be associated with a label or otherwise have their usage and intent exposed to all users. This may be done using (in order of preference):

  - [[WLabel]] or by using the WDropdown in a [[WField]] (preferred) this is required if the label must be visible in the
UI; or
  - using the [[toolTip|WComponents toolTip property]] property if the label does not have to be visible in the UI; or
  - using the [[accessibleText|WComponents accessibleText property]] property of WDropdown.

When designing a UI containing a WDropdown the [[WLabel]] **must** be placed immediately **before or above** the control.

A WDropdown which is _not_ appropriately labelled may display an [[unlabelled control warning|unlabelled inputs]].

### Access Keys

A [[WLabel]] for a WDropdown may be given an [[access key|Using Access Keys]] to provide rapid keyboard access.

## Sample screen captures

The images in this document show how WDropdown is rendered in Safari on OS X.

  - Editable

  ![Screen shot of WDropdown](img/WDropdown.png)
  - Editable with [type property](#the-type-property) `COMBO`:

  ![Screen shot of WDropdown with type COMBO](img/WDropdown_combo.png)
  - Disabled:

  ![Screen shot of disabled WDropdown](img/WDropdown_disabled.png)
  - Open with many options:

  ![Screen shot of open WDropdown with many options](img/WDropdown_big_open.png)

## Performance optimisation

The performance of WDropdowns which share a common list of selectable options can be significantly improved by specifying that the options be supplied using a [[caching data list|DataLists]]. If the WDropdown has many options (for example a list of countries) then it is _usually_ worth caching the [[data list|DataLists]] as even a single subsequent load will have improved performance.

![Screen shot of open WDropdown with many options](img/WDropdown_big_open.png)

## No selection

WDropdown does not support [[implicit null selection|WComponents null selection]] therefore it is not practical to determine 'incompleteness' unless the [type property](#the-type-property) is `COMBO`. To overcome this an option may be marked as being a `null` option which, if selected, is deemed to be the equivalent of no selection being made.

When a null option is specified this is still a valid complete state for the component but will trigger a validation error (includung client validation if enabled).

## UI properties

The following are the properties of WDropdown which are available for manipulation within an application and which have a UI consequence.

### The type property

This feature is deprecated and Type.COMBO should be replace with [[WTextField]] and [[WSuggestions]].

The type property determines the output and interaction model for WDropdown. The default is to not set a type. This results in WDropdown creating a standard HTML select element and is the default for this property. This should be used for most WDropdowns as it provides the best performance and produces a commonly used and easily recognised form control.

#### Type COMBO

This type will produce a compound widget which corresponds to the WAI-ARIA role of combo. The output of this type allows the user to add values which are not in the data list for the component. Selectable Option Groups are ignored and all Selectable Options are placed in a single list.

![Screen shot of open WDropdown with type COMBO](img/WDropdown_combo.png)

### The optionWidth property

This feature is deprecated. This property applies only to WDropdowns of type COMBO and is used to specify the wrap point within the options and width of the compound control.

### The disabled property

A WDropdown may be disabled on page load. When disabled the WDropdown will not respond to user input or interaction.

This property may be used in conjunction with [[WSubordinateControl]] controls to enable or disable content without making another server call.
![Screen shot of dusbaled WDropdown](img/WDropdown_disabled.png)

### The hidden property

A WDropdown may be hidden on page load. When hidden the WDropdown is not available to any compliant user agent. It is present in the source and is not obscured in any way. This property is determined by a [[WSubordinateControl]]. When a WDropdown is hidden a [[WLabel]] associated with it is also hidden.

### The required property

This property marks a WDropdown as being a mandatory field in the UI. The primary indicator of this is the presence of the required attribute on the HTML select element. The [[WLabel]] for the component is decorated with a visual indicator that the component is mandatory as a secondary indicator.

### The readOnly property

The readOnly property changes the output rendering of the WDropdown so that it appears as a appears as text output of the value of the control. The control is not able to be interacted with by the user and does not return any value back to the application.

A WDropdown in a readOnly state may be the target of a [[WSubordinateControl]] or [[WAjaxControl]]. If it is the target of an AJAX action its state may be changed to remove the readOnly setting.

### The toolTip property

See [[toolTip|WComponents toolTip property]]. This property may be used to create an accessible label equivalent for the component if the application design precludes the presentation of a visible label.

### Default focus

A WDropdown in an enabled, interactive state may be set as the default focus point for a page. If this is specified it **must** comply with accessibility principles regarding focus and not put users into a position where they may skip content required for full understanding of the current view.

### The htmlClass property

This property allows one or more values to be added to the component's select element (or wrapper element if in a read-only state). This can be used for fine-grain styling of specific components but should be used with care. For more information see [[WComponents HTML class property]].

## The size of a WDropdown

A WDropdown will occupy a content box with height determined by the user agent but which is usually slightly larger than the content box of a line of text. The baseline and text-top of a line of text in a SELECT element correspond with the baseline and text-top of text content in the same line and block.

The width of a WDropdown with no type is determined by the width of the longest option in that WDropdown and the widget set of the user agent displaying the dropdown. In modern browsers this width is limited to the width of the parent container's content box. This is not possible in Internet Explorer before version 9 due to creating significant usability flaws.

The width of a WDropdown of type COMBO is determined by its `optionWidth` property.

## SubmitOnChange

If set then changing the selected state of the WDropdown will cause a form submission unless the WDropdown is also a trigger of a [[WAjaxControl]]. This can cause a significant accessibility failure. You should consult the Submit on change documentation for more information before specifying this property be set. This is under review and _may_ be deleted without notice.

## Related components

  - [[WMultiDropdown]]
  - [[WSuggestions]]
  - [[WComponent form controls]]

### Alternate single selection components

  - [[WRadioButton]]
  - [[WRadioButtonSelect]]
  - [[WSingleSelect]]

## Further information

  - [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WDropdown.html);
  - [SchemaDoc](http://bordertech.github.io/wcomponents/schema/dropdown_xsd.html);
  - [HTML Specification](https://html.spec.whatwg.org/multipage/forms.html#the-select-element);
  - [WAI-ARIA combobox guidelines](http://www.w3.org/TR/wai-aria-practices/#combobox)
  - [[List of WComponents]].
