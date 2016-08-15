WField is a necessary child of a [[WFieldLayout]] and is the container for each individual label:control pair in the layout. It is a simple container for labels and form controls. WField may be the target of a [[WAjaxControl]] or [[WSubordinateControl]].

The illustration shown a sample various WComponents added to WFields in a [[WFieldLayout]].

![Sample WFields in a WFieldLayout](img/WField.png)

<!-- TOC depthFrom:2 depthTo:4 withLinks:1 updateOnSave:0 orderedList:0 -->

- [Creating a WField](#creating-a-wfield)
- [The inputWidth property](#the-inputwidth-property)
- [The hidden property](#the-hidden-property)
- [Related components](#related-components)
- [Further information](#further-information)

<!-- /TOC -->

## Creating a WField
WField does not have a public constructor and may be instantiated only from [[WFieldLayout]] using one of the `addField` methods. WFields are always created in the same way: [[WFieldLayout]] will determine the correct order of label and input.

``` java
// Given WFieldLayout `layout`
// Add a WField with a text label and an input control `input`
WField aField = layout.addField("The label", input);

// Add a WField with a WLabel `label` and an input control `input`
WField anotherField = layout.addField(label, input);

// Add a WField with a WButton `button`. This exists because it is
// common to add a button into the `input` column of a field layout
// but the button is self labelling so should not have a WLabel
// associated with it.
WField buttonField = layout.addField(button)
```

Under most common circumstances there is no _absolute_ need to get a handle on the WField. This would be necessary if the WField was to be a target for a [[WSubordinateControl]] or [[WAjaxControl]] or if further methods were to be called on the WField.

## The inputWidth property
This property may be used to adjust the apparent width of the WComponent in the WField. It accepts integer values (0-100) and translates these as a percentage of the width of the parent container's content box. The available space will be determined by the parent [[WFieldLayout's `labelWidth` property|WFieldLayout#the-labelwidth-property]]. If this property is used at all then it is almost always set to 100 to make the control fill the available space; the following illustration shows two [[WTextField]] components each in a WField, the first WField has `inputWidth` 100 and neither [[WTextField]] has a predetermined size.

![Screenshot showing two WTextFields the first is in a WField with inputWidth 100](img/WField-inputWidth.png)

In most cases setting an `inputWidth` will make the control in the WField occupy the requested space. The following are exceptions:

* radio buttons and check boxes are unaffected by this setting;
* file upload fields are unaffected by these fields in all W3C standards compliant user agents;
* [[dropdown lists|WDropdown]] (including [[multi-dropdown|WMultiDropdown]]) and [[list boxes|WSingleSelect]] may be rendered unusable or inaccessible if they are placed in a WField with this property set if the requested width is less than the native width of the element if the browser is Internet Explorer before version 9.

``` java
// Set inputWidth on a WField in WFieldLayout `layout`
layout.addField(someLabel, someInput).setInputWidth(100);
```

## The hidden property
A WField may be hidden on page load. This property is determined by a [[WSubordinateControl]]. When hidden the WField is not available to any compliant user agent. It is present in the source and is not obscured in any way.

## Related components
* [[WFieldLayout]]

## Further information
* [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WField.html);
* [SchemaDoc](https://bordertech.github.io/wcomponents/schema/fieldLayout_xsd.html#field);
* [[List of WComponents]].
