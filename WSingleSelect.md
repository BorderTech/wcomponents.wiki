WSingleSelect is a component for creating a single select list which is scrollable rather than dropdown. WMultiSelect is a component for creating a multi-select list control. WMultiSelect is almost identical to WSingleSelect and redirects here. All references to WSingleSelect in this page can be inferred to apply to WMultiSelect unless explicitly indicated otherwise. Any differences are highlighted in the text.

Both WSingleSelect and WMultiSelect allow for [[implicit null selection|WComponents null selection]] (unlike [[WDropdown]] or [[WRadioButtonSelect]]).

## HTML output

WSingleSelect and WMultiSelect both output a HTML select element. This is a labelable, interactive form-bound control and may not be placed in any context which forbids this content type. WMultiSelect has the HTML select element's `multiple` attribute set.

## UI Properties

The following are the properties of WSingleSelect and WMultiSelect which are available for manipulation within an application and which have a UI or interaction consequence.

### The rows property

This property specifies the number of rows to show in the select. It is an optional property with no default value. If this property is not set then WSingleSelect will occupy 4 rows; WMultiSelect's height will be determined by the user agent and is commonly 4 rows. The minimum setting for this property is 2 which is determined to remove usability problems which occur if only one row is specified.

### The disabled property

Both WSingleSelect and WMultiSelect may be disabled on page load. When disabled the component will not respond to user input or interaction. This property may be used in conjunction with [[WSubordinateControl]] controls to enable or disable content without making another server call.

### The hidden property

Both may be hidden on page load. When hidden the component is not available to any compliant user agent. It is present in the source and is not obscured in any way. This property is determined by a [[WSubordinateControl]]. When a WSingleSelect or WMultiSelect is hidden a [[WLabel]] associated with it is also hidden.

### The required property

This property marks a WSingleSelect or WMultiSelect as being a mandatory field in the UI. The [[WLabel]] for the component is also decorated with a visual indicator that the component is mandatory.

### The readOnly property

The `readOnly` property changes the output rendering of the component so that it appears as a appears as text output of the value of the control. The control is not able to be interacted with by the user and does not return any value back to the application. WMultiSelect will output a list of all selected values.

When in a `readOnly` state the component may be the target of a [[WSubordinateControl]] or [[WAjaxControl]]. If it is the target of an AJAX action its state may be changed to remove the `readOnly` setting.

### The toolTip property

See [[toolTip|WComponents toolTip property]]. This property may be used to create an accessible label equivalent for the component if the application design precludes the presentation of a visible label.

### Default focus

A WSingleSelect or WMultiSelect in an enabled, interactive state may be set as the default focus point for a page. If this is specified it **must** comply with accessibility principles regarding focus and not put users into a position where they may skip content required for full understanding of the current view.

### The htmlClass property

This property allows one or more values to be added to the component's select element (or wrapper element if in a read-only state). This can be used for fine-grain styling of specific components but should be used with care. For more information see [[WComponents HTML class property]].

## Additional properties of WMultiSelect

### The min property

This property is an integer and is used to set a minimum number of options which should be selected if any selection is made. It should not be specified as 1; if the component must have a selection then the required property should be used, if the component is optional and the minimum number of selections, if any are made, is 1 then setting the min property is superfluous and merely adds unnecessary testing overhead. If this property is set then the minimum number of options which are to be selected should be indicated in the [[WLabel]] for the component.

#### min does not imply mandatory
Setting a `min` will not automatically make the component mandatory. The `min` is validated only if the user has made any selection. To make a component mandatory use the `required` property. These properties may be used in conjunction to enforce a required minimum selection by the user.

### The max property

This property indicates the maximum number of options which may be selected. If set then an indication of this should be included in the component's [[WLabel]].


## Cacheable options and performance

The performance of WSingleSelect or WMultiSelect which share a common list of selectable options can be significantly improved by specifying that the options be supplied using a [[caching data list|DataLists]].

## Access Keys

The component may be given an [[access key|Using Access Keys]] to provide rapid keyboard access.

## Related components

* [[WComponent form controls]]

### Alternative single selection components

* [[WDropdown]]
* [[WRadioButton]]
* [[WRadioButtonSelect]]
* [[WTree]]

### Alternative multi selection components

* [[WCheckBoxSelect]]
* [[WMultiDropdown]]
* [[WMultiSelectPair]]
* [[WTree]]

## Further information

* [JavaDoc - WMultiSelect](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WMultiSelect.html);
* [JavaDoc - WSingleSelect](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WSingleSelect.html);
* [SchemaDoc](http://bordertech.github.io/wcomponents/schema/listBox_xsd.html);
* [HTML Specification](https://html.spec.whatwg.org/multipage/forms.html#the-select-element);
* [[List of WComponents]].
