WSelectToggle is a component which creates a tool for selecting all or none of a group of [[WCheckBox]] and/or [[WCheckBoxSelect]] components. It may be output as text or a control which appears as a tri-state check box control.

## HTML output

The output of WSelectToggle depends upon the value of its `renderAs` property. When this is `TEXT` the WSelectToggle outputs a HTML span element wrapper with a WAI-ARIA role of radiogroup. This wrapper contains a span element with the term "Select" and two HTML button elements with a WAI-ARIA role of radio since their selection is mutually exclusive; otherwise the output is a single HTML button element with WAI-ARIA role of checkbox.

## UI Properties

The following are the properties of WSelectToggle which are available for manipulation within an application and which have a UI or interaction consequence.

### The renderAs property

This property determines the appearance of the WSelectToggle. It has two possible values:

* `TEXT` (default) the control is rendered as two text buttons.
* `CONTROL` the control is rendered as a button with the appearance of a tri-state check box. The state of the tri-state check box is determined by the selected state of the controlled [[WCheckBox]] &/or [[WCheckBoxSelect]] controls where checked means all controlled check boxes are selected, uncheck means none are selected and the indeterminate state indicates that some are selected.

## The disabled property

A WSelectToggle may be disabled on page load. When disabled the WSelectToggle will not respond to user input or interaction. This property may be used in conjunction with [[WSubordinateControl]] controls to enable or disable content without making another server call.

## Related components

* [[WCheckBox]]
* [[WCheckBoxSelect]]

## Further information

* [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WSelectToggle.html);
* [JSDoc](http://bordertech.github.io/wcomponents/jsdoc/module-wc_ui_selectToggle.html);
* [SchemaDoc](http://bordertech.github.io/wcomponents/schema/selectToggle_xsd.html);
* [[List of WComponents]].
