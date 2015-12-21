WMultiDropdown is a component for creating a multi-select tool from a sequence of single-select dropdowns. WMultiDropdown does not support [[implicit null selection|WComponents null selection]]. If a null option is a valid selection then it must be explicitly added to the Selectable Options. Options may be grouped into Selectable Option Groups.

## HTML output and restrictions

WMultiDropdown outputs a HTML fieldset element. The drop down elements are then placed inside this fieldset. WMultiDropdown outputs non-phrasing content and form-related interactive content and must not be used in any context which forbids these content categories.

When in read-only mode the WMultiDropdown will output a HTML div element containing a list of the selected options (if any) output as HTML span elements. When in read-only mode WMultiDropdown outputs non-phrasing content.

## Labeling a WMultiDropdown

All WMultiDropdown in a UI must be associated with a label. This may be done using:

* [[WLabel]] (preferred) this is required if the label must be visible in the UI; or
* using the `toolTip` property if the label does not have to be visible in the UI.

The [[WLabel]] for a WMultiDropdown is output as the fieldset's legend element.

## UI Properties

The following are the properties of WMultiDropdown which are available for manipulation within an application and which have a UI or interaction consequence.

### The min property

This property is an integer and is used to set a minimum number of unique options which should be selected. It should not be specified as 1; if the component must have a selection then the `required` property should be used, if the component is optional and the minimum number of selections, if any are made, is 1 then setting the min property is superfluous and merely adds unnecessary testing overhead. If this property is set then the minimum number of options which are to be selected must be indicated in the [[WLabel]] for the component.

#### min does not imply mandatory
Setting a `min` will not automatically make the component mandatory. The `min` is validated only if the user has made any selection. To make a component mandatory use the `required` property. These properties may be used in conjunction to enforce a required minimum selection by the user.

### The max property

This property is an integer and is used to set a maximum number of unique options which may be selected. If this property is set then an indication of the maximum number of allowed selections should be given to the user within the associated [[WLabel]].

### The disabled property

A WMultiDropdown may be disabled on page load. When disabled the WMultiDropdown will not respond to user input or interaction and all dropdowns will be disabled. This property may be used in conjunction with [[WSubordinateControl]] controls to enable or disable content without making another server call.

### The hidden property

A WMultiDropdown may be hidden on page load. When hidden the WMultiDropdown is not available to any compliant user agent. It is present in the source and is not obscured in any way. This property is determined by a [[WSubordinateControl]]. When a WMultiDropdown is hidden a [[WLabel]] associated with it is also hidden.

### The readOnly property

The `readOnly` property changes the output rendering of the WMultiDropdown so that it appears as a text representation of the control. The control is not able to be interacted with by the user and does not return any value back to the application. Only those options which are selected according to the last submitted state of the control are output in `readOnly` mode.

A WMultiDropdown in a readOnly state may be the target of a [[WSubordinateControl]] or [[WAjaxControl]]. If it is the target of an AJAX action its state may be changed to remove the readOnly setting.

### The toolTip property

The `toolTip` property is an optional piece of text which can be used to provide a title attribute to the WMultiDropdown's output element. This is then exposed in some user agents as a hover-effect "tool tip". This property may be used to create an accessible label equivalent for the component if the application design precludes the presentation of a visible label.

### The required property

This property marks a WMultiDropdown as being a mandatory field in the UI. The [[WLabel]] for the component is also decorated with a visual indicator that the component is mandatory. When a WMultiDropdown is marked as mandatory no individual check box is mandatory. Mandatory indicates that at least one option must be selected.

## Cacheable options and performance

The performance of WMultiDropdown can be significantly improved by specifying that the options be supplied using a [[caching data list|DataLists]].

## Related components

* [[WDropdown]]
* [[WComponent form controls]]

## Alternative multi select components

* [[WCheckBoxSelect]]
* [[WMultiSelect|WSingleSelect]]
* [[WMultiSelectPair]]

## Further information

* [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WMultiDropdown.html);
* [SchemaDoc](https://bordertech.github.io/wcomponents/schema/multiDropdown_xsd.html);
* [[List of WComponents]].
