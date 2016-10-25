WFieldLayout is a component for setting a consistent layout for a group of form controls and their associated labels. When form controls are added to the UI they should almost always be added to a WFieldLayout. WFieldLayout may be the target of a [[WAjaxControl]] or [[WSubordinateControl]].

<!-- TOC depthFrom:2 depthTo:4 withLinks:1 updateOnSave:0 orderedList:0 -->

- [Sample appearance](#sample-appearance)
- [Why use WFieldLayout](#why-use-wfieldlayout)
- [Accessibility](#accessibility)
	- [Choosing an appropriate layout](#choosing-an-appropriate-layout)
- [Creating a WFieldLayout](#creating-a-wfieldlayout)
- [Adding fields](#adding-fields)
- [Properties of WFieldLayout](#properties-of-wfieldlayout)
	- [The layout property](#the-layout-property)
	- [The labelWidth property](#the-labelwidth-property)
		- [Interaction of labelWidth and layout](#interaction-of-labelwidth-and-layout)
		- [STACKED WFieldLayout with labelWidth set](#stacked-wfieldlayout-with-labelwidth-set)
	- [The hidden property](#the-hidden-property)
- [Responsive design](#responsive-design)
- [Margins](#margins)
- [Related components](#related-components)
- [Further information](#further-information)

<!-- /TOC -->

## Sample appearance

WFieldLayout is itself transparent and is used to arrange labels and input components in a consistent and accessible manner. The illustration shown a sample various WComponents added to a WFieldLayout using [[WField]].

![Sample WFields in a WFieldLayout](img/WField.png)

## Why use WFieldLayout

WFieldLayout is the primary and recommended tool for adding label:control pairs to a WComponents [[application|WApplication]].

The main advantage of WFieldLayout is that it is not necessary to:

   - know the correct order of labels and inputs; or
   - know what type of input control (a simple [[labelable input|WComponent form controls#wcomponents-which-output-labelable-elements]] or a [[complex form control|WComponent form controls#wcomponents-which-output-complex-form-controls]]); or
   - know whether a WComponent is even a [[data input component|WComponent form controls]].

As an example, to create the layout above using [[WFieldLayout]] and WField one _could_ use Java similar to the following:

``` java
WFieldLayout layout = new WFieldLayout();
layout.addField("WTextField 1", new WTextField());
layout.addField("WTextField 2", new WTextField());
layout.addField("WCheckBox", new WCheckBox());
```

WFieldLayout is a potential target component for both [[WAjaxControl]] and [[WSubordinateControl]] and is also a [[Marginable|Margin]] component. Therefore it can almost always be used as a primary layout component without being wrapped in a [[WPanel]].

## Accessibility

WFieldLayout helps with maintaining accessible forms by ensuring an input control, even a [[complex form control|WComponent form controls#wcomponents-which-output-complex-form-controls]], is labelled in the most appropriate way and when the label is visible in the UI it is in the appropriate position relative to the labelled control. The label:control pairs are added in the same way for all controls and WFieldLayout determines the correct output.

In the illustration below three fields are added to the WFieldLayout. They are added all in the same way and WFieldLayout correctly positions the labels dependent on the labelled component. The required field markers are also positioned variously depending on the location of the "label".

![Example WFieldLayout showing different label positions](img/WFieldLayout.png)

``` java
// Set up the form controls somewhere. We can assume they have each
// been initialised and set up appropriately.

// Most simple input have the label before the control.
// WTextField is a typical example of one of these.
WTextField tfQuestion;

// Check boxes and radios have the label after the control.
WCheckBox cbCheck;
WRadioButton radio;

// Complex form controls are output inside a HTML fieldset element
// so the "label" is not a label element at all.
// WRadioButtonSelect is an example of these types of controls.
WRadioButtonSelect rbSelect;

// ...
// Add the controls to WFieldLayout `layout`. Note that the type
// and position of the label relative to the input is not important.
layout.addField("This is a question", tfQuestion);
layout.addField("This is a checkbox", cbCheck);
layout.addField("This is a radio button", radio);
layout.addField("Choose a shape", rbSelect);
```

### Choosing an appropriate layout

As in all things with design the most appropriate [layout](#the-layout-property) for a WFieldLayout will be determined by the content — in this case the information architecture of the labels and form control components — and expected use cases including expected platforms (such as small screen mobile devices).

If your labels are lengthy or you have numerous large multi-line text inputs or other large input controls then `STACKED` will give the cleanest layout. There are significant accessibility arguments in favour of `STACKED`, especially in the area of assisting users with certain cognitive issues.

For simple forms with short labels and small controls then `FLAT` is commonly used. This is a reasonable layout with few significant accessibility barriers. `FLAT` can become unwieldy if the label content is large causing long wrapped labels as is illustrated in the following diagram:

![Comparisons of layouts with a long label](img/WFieldLayout-longLabel.png)

## Creating a WFieldLayout

WFieldLayout has a simple constructor and a constructor which can accept a layout.

```java
WFieldLayout layout = new WFieldLayout();
WFieldLayout flatLayout = new WFieldLayout(WFieldLayout.LAYOUT_FLAT);
WFieldLayout stackedLayout = new WFieldLayout(WFieldLayout.LAYOUT_STACKED);
```

Each [[WField]] is added to the WFieldLayout using `addField`. See [[WField]] for more information.

## Adding fields

WComponents are added to a WFieldLayout using `addField`. There are three overloaded versions of this:

* `addField(WButton)`
* `addField(String, WComponent)`
* `addField(WLabel, WComponent)`

``` java
// With WFieldLayout layout
//...
// addField with String label and WTextField givenName
layout.addField("Given name", givenName);
// addField with i18n token (String) FAMILY_NAME & WTextField familyName
layout.addField(FAMILY_NAME, familyName);
// addField with WLabel dobLabel & WDateField dobDate
layout.addField(dobLabel, dobDate);
// addField with WButton saveButton
layout.addField(saveButton);
```

`addField` returns the [[WField]] which was added.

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

``` java
// Set the label:input proportions to ~ 1:2.
// With WFieldLayout layout:
layout.setLabelWidth(33);
```

#### Interaction of labelWidth and layout

When the [`layout` property](#the-layout-property) is `STACKED` the label for each control may extend across the entire available width of the parent element's content box. In this case the `labelWidth` property does not limit this width but does still indent the form controls. This allows a form segment to be predominantly `FLAT` but to have interspersed `STACKED` WFieldLayouts when the content of the [[WLabel]] is longer than can be sensibly contained within the `labelWidth`.

#### STACKED WFieldLayout with labelWidth set

This diagram shows a `FLAT` WFieldLayout and a `STACKED` WFieldLayout both with the same `labelWidth` to illustrate the indentation of the form controls in the `STACKED` WFieldLayout.

![Example showing the effect of labelWidth](img/WFieldLayout-labelWidth.png)

### The hidden property

A WFieldLayout may be hidden on page load. This property is determined by a [[WSubordinateControl]]. When hidden the WFieldLayout is not available to any compliant user agent. It is present in the source and is not obscured in any way.

## Responsive design

When the layout is `FLAT` but the user has a narrow viewport the WFieldLayout will reflow to have an appearance identical to that of layout `STACKED` with no `labelWidth` set. The `labelWidth` property is ignored when the viewport is narrow for both `FLAT` and `STACKED` layouts. See [[Responsive Design]] for more information.

## Margins

WFieldLayout is a [[marginable|Margin]] component.

In some themes immediate sibling WFieldLayouts are automatically spaced so that the inter-field-layout gap is the same as the theme's intra-field-layout gaps for [[WField]]s within the WFieldLayout. This allows a mixture of WFieldLayout layouts without having to use a wrapping [[FlowLayout|WPanel FlowLayout]] and which allows the gap between WFieldLayouts to flex with viewport size if required.

## Related components

* [[WField]]
* [[WFieldSet]]
* [[WPanel]]

## Further information

* [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WFieldLayout.html);
* [[List of WComponents]].
