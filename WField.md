WField is a necessary child of a [[WFieldLayout]] and is the container for each individual label:control pair in the layout. It is a simple container for labels and form controls. WField may be the target of a [[WAjaxControl]] or [[WSubordinateControl]].

The illustration shown a sample various WComponents added to WFields in a [[WFieldLayout]].

![Sample WFields in a WFieldLayout](img/WField.png)

## Styling WField

WField is a restrictive layout tool for form controls and their associated labels. Only the inputWidth property is available to applications to influence the appearance of the WField and this acts upon the added WComponent.

## UI Properties

The following are the properties of WField which are available for manipulation within an application and which have a UI consequence.

### The inputWidth property

This property may be used to adjust the width of the WComponent in the WField. It accepts integer values (0-100) and translates these as a percentage of the width of the parent container's content box. The available space will be determined by the parent [[WFieldLayout]]'s `labelWidth` property. If this property is used at all then it is almost always set to 100 to make the control fill the available space; the following illustration shows two [[WTextField]] components each in a WField, the first WField has `inputWidth` 100 and neither [[WTextFields]] has a predetermined size.

![Comparison of two WTextFields the first is in a WField with inputWidth 100](img/WField-inputWidth.png)

In most cases setting an `inputWidth` will make the control in the WField occupy the requested space. The following are exceptions:

* Radio buttons and check boxes are unaffected by this setting
* File upload fields are unaffected by these fields in all W3C standards compliant user agents.
* Dropdown lists, including multi-dropdown and list boxes may be rendered unusable or inaccessible if they are placed in a WField with this property set if the requested width is less than the native width of the element. This does not effect dropdown lists (or multi-dropdown) in any browser other than Internet Explorer before version 9.
* If the `inputWidth` is such that the available space falls below approximately 190px then the calendar opener button of a date input field _may_ wrap to the next line relative to its date input field.

### The hidden property

A WField may be hidden on page load. This property is determined by a [[WSubordinateControl]]. When hidden the WField is not available to any compliant user agent. It is present in the source and is not obscured in any way.

## Related components

* [[WFieldLayout]]

## Further information

* [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WField.html);
* [SchemaDoc](https://bordertech.github.io/wcomponents/schema/fieldLayout_xsd.html#field);
* [[List of WComponents]].
