WFieldLayout is a component for setting a consistent layout for a group of form controls and their associated labels. When form controls are added to the UI they should almost always be added to a WFieldLayout. WFieldLayout may be the target of a [[WAjaxControl]] or [[WSubordinateControl]].

A Simple WFieldLayout with several WFields:

![Example WFieldLayout](img/WFieldLayout.png)

## Properties of WFieldLayout
The following are the properties of WFieldLayout which are available for manipulation within an application and which have a UI consequence.

### The layout property
The `layout` property determines the visual layout of the form controls and their labels. Available settings for this property are:

* `FLAT` in which the label is in line with and before the form control

  ![Example of a WFieldLayout with layout FLAT](img/WFieldLayout.png)
* `STACKED` in which the label is above the form control

  ![Example of a WFieldLayout with layout STACKED](img/WFieldLayout-stacked.png)

**Note:** In all layouts the label for a radio button or for a check box will be placed in line with and immediately after the form control.

### The labelWidth property
The `labelWidth` property determines the space available for the label for each control added to the WFieldLayout. It is an integer (0-100) and is translated as a percentage of the width of the container element's content box. The `labelWidth` is used to ensure that form controls align vertically. If the content of a [[WLabel]] exceeds the available width it will wrap. This may cause come issues with labels for some WComponents. This is discussed in detail in [[WComponents which output form controls|WComponent form controls]].

If the `labelWidth` is not specified it will be determined by the theme. If your UI requires a split of any other proportion it must be explicitly stated in your UI specification for all WFieldLayouts.

#### Interaction of labelWidth and layout
When the `layout` property is `STACKED` the label for each control may extend across the entire available width of the parent element's content box. In this case the `labelWidth` property does not limit this width but does still indent the form controls. This allows a form segment to be predominantly `FLAT` but to have interspersed `STACKED` WFieldLayouts when the content of the [[WLabel]] is longer than can be sensibly contained within the `labelWidth`.

##### STACKED WFieldLayout with labelWidth set
This diagram shows a `FLAT` WFieldLayout and a `STACKED` WFieldLayout both with the same `labelWidth` to illustrate the indentation of the form controls in the `STACKED` WFieldLayout.

![Example showing the effect of labelWidth](img/WFieldLayout-labelWidth.png)

### The hidden property
A WFieldLayout may be hidden on page load. This property is determined by a [[WSubordinateControl]]. When hidden the WFieldLayout is not available to any compliant user agent. It is present in the source and is not obscured in any way.

## Choosing an appropriate layout
As in all things with design the most appropriate layout for a WFieldLayout will be determined by the content — in this case the information architecture of the labels and form control components — and expected use cases including expected platforms (such as small screen mobile devices) .

If your labels are lengthy or you have numerous large multi-line text inputs or other large input controls then `STACKED` will give the cleanest layout. There are significant accessibility arguments in favour of `STACKED`, especially in the area of assisting users with certain cognitive issues.

For simple forms with short labels and small controls then `FLAT` is commonly used. This is a reasonable layout with few significant accessibility barriers. `FLAT` can become unwieldy if the label content is large causing long wrapped labels as is illustrated in the following diagram:

![Comparisons of layouts with a long label](img/WFieldLayout-longLabel.png)

### Mobile and small-screen layouts
When the layout is `FLAT` but the user has a narrow viewport the WFieldLayout will reflow to have an appearance identical to that of layout `STACKED` with no `labelWidth` set. The `labelWidth` property is ignored when the viewport is narrow for both `FLAT` and `STACKED` layouts.

## Margins
WFieldLayout is a [[marginable|Margin]] component.

## Related components
* [[WField]]
* [[WFieldSet]]
* [[WPanel]]

## Further information

* [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WFieldLayout.html);
* [SchemaDoc](https://bordertech.github.io/wcomponents/schema/fieldLayout_xsd.html);
* [[List of WComponents]].
