## tl;dr
This is a very long page outlining _some_ of the HTML class attribute values used in wcomponents-theme. It is here should you ever want to build [[application-level CSS|Adding custom CSS]] (not recommended) and can't be arsed with attribute selectors.

## Contents
* [Default class names](#default-class-names)
  * [UI components](#ui-components)
     * [Classes based on properties](#classes-based-on-properties)
  * [Sub-components](#sub-components)
  * [Class names not based on the XML schema](#class-names-not-based-on-the-xml-schema)
    * [Common classes](#common-classes)
    * [Utility classes](#utility-classes)
      * [Included libraries](#included-libraries)
    * [Other class values](#other-classes)
* [Use in CSS](#use-in-css)
* [Use in JavaScript](#use-in-javascript)
* [Related topics](#related-topics)
* [Notes](#notes)

# Default class names
**New in WComponents post - version 1.0.3**

This is a map of WComponents to html class attribute values where a particular component is _expected_ to have the class attribute on its _outermost_ element **and** that attribute will include the associated class name. Unless otherwise indicated **none** of this applies to version 1.0.3 or before.

## UI components

Most UI components have an XML schema which defines the output element for that component. The transformed HTML outer element will then contain a class attribute which will contain the value as indicated in the table below. **NOTE** that this is _recommended_ but may be over-ridden and changed completely in any given theme as the WComponents core maintainers are _not_ able (or willing) to prevent XSLT or renderer overrides.

| WComponent                     | Class value          |v1.0.3 class value |
|--------------------------------|----------------------|-------------------|
|[[WAbbrText]]                   |`wc-abbr`             |`abbr`             |
|[[WApplication]]                |`wc-application `     |n/a                |
|[[WAudio]]                      |`wc-audio`            |n/a                |
|[[WButton]]                     |`wc-button`           |`button`           |
|[[WCheckBox]]                   |`wc-checkbox`         |`checkBox`         |
|[[WCheckBoxSelect]]             |`wc-checkboxselect`   |`checkBoxSelect`   |
|[[WCollapsible]]                |`wc-collapsible`      |`collapsible`      |
|[[WCollapsibleToggle]]          |`wc-collapsibletoggle`|`expandCollapseAll`|
|[[WColumn]]                     |`wc-column`           |`column`           |
|[[WDateField]]                  |`wc-datefield`        |`dateField`        |
|[[WDecoratedLabel]]             |`wc-decoratedlabel`   |`decoratedLabel`   |
|[[WDefinitionList]]             |`wc-definitionlist`   |`definitionList`   |
|[[WDialog]]                     |`wc-dialog`           |n/a                |
|[[WDropdown]]                   |`wc-dropdown`         |`dropdown`         |
|[[WEmailField]]                 |`wc-emailfield`       |`emailField`       |
|[[WField]]                      |`wc-field`            |`field`            |
|[[WFieldLayout]]                |`wc-fieldlayout`      |`fieldLayout`      |
|[[WFigure]]                     |`wc-figure`           |`figure`           |
|[[WFileWidget]]                 |`wc-fileupload`       |`fileUpload`       |
|[[WHeading]]                    |`wc-heading`          |`heading`          |
|[[WHorizontalRule]]             | n/a use hr element   |n/a                |
|[[WImage]]                      |`wc-image`            |`image`            |
|[[WLabel]]                      |`wc-label`            |n/a - `label` only reliably applied to faux-labels|
|[[WLink]]                       |`wc-link`             |n/a                |
|[[WMenu]]                       |`wc-menu`             |`menu`             |
|[[WMenuItem]]                   |`wc-menuitem`         |`menuItem`         |
|[[WMessageBox]]                 |`wc-messagebox`       |`messageBox`       |
|[[WMultiDropdown]]              |`wc-multidropdown`    |n/a                |
|[[WMultiFileWidget|WFileWidget]]|`wc-fileupload`       |`fileUpload`       |
|[[WMultiSelect| WSingleSelect]] |`wc-listbox`          |`listBox`          |
|[[WMultiSelectPair]]            |`wc-multiselectpair`  |`multiSelectPair`  |
|[[WMultiTextField]]             |`wc-multitextfield`   |n/a                |
|[[WNumberField]]                |`wc-numberfield`      |`numberField`      |
|[[WPanel]]                      |`wc-panel`            |`panel`            |
|[[WPartialDateField]]           |`wc-datefield`        |`dateField`        |
|[[WPasswordField]]              |`wc-passwordfield`    |`passwordField`    |
|[[WPhoneNumberField]]           |`wc-phonenumberfield` |`phoneNumberField` |
|[[WPrintButton]]                |`wc-printbutton`      |`printButton`      |
|[[WProgressBar]]                |`wc-progressbar`      |n/a                |
|[[WRadioButton]]                |`wc-radiobutton`      |n/a                |
|[[WRadioButtonSelect]]          |`wc-radiobuttonselect`|`radioButtonSelect`|
|[[WRow]]                        |`wc-row`              |`row`              |
|[[WSection]]                    |`wc-section`          |`section`          |
|[[WSelectToggle]]               |`wc-selecttoggle`     |`selectToggle`     |
|[[WSeparator]]                  |`wc-separator`        |n/a                |
|[[WShuffler]]                   |`wc-shuffler`         |`shuffler`         |
|[[WSingleSelect]]               |`wc-listbox`          |`listBox`          |
|[[WSkipLinks]]                  |`wc-skiplinks`        |`skipLinks`        |
|[[WStyledText]]                 |`wc-text`             |n/a                |
|[[WSubMenu]]                    |`wc-submenu`          |`submenu`          |
|[[WTab]]                        |`wc-tab`              |`tab`              |
|[[WTable]]                      |`wc-table`            |`table`            |
|[[WTabSet]]                     |`wc-tabset`           |`tabset`           |
|[[WTextArea]]                   |`wc-textarea`         |`textArea`         |
|[[WTextField]]                  |`wc-textfield`        |`textField`        |
|[[WValidationErrors]]           |`wc-validationerrors` |n/a                |
|[[WVideo]]                      |`wc-video`            |n/a                |

### Classes based on properties

Some UI components have an value in the HTML class attribute of the outer element based on the value of a component property. This is in _addition_ to the class value based on the component as outlined above. The possible values values of this class are provided by the XML schema for the component. The property will have a token restriction in the schema and each enumeration value of that restriction will be a possible value.

If the schema property has a default value then that value is _not_ guaranteed to form part of the class attribute's value as it may not appear in the XML.

Note that in the table below the Java property is a private member of the WComponent's class unless prefixed by the type; for example `renderAsLink` is private on [[WButton]] but `WPanel.Type` is public on [[WPanel]].

|WComponent / sub-component |property                      |schema attribute|Exceptions|
|---------------------------|------------------------------|----------------|----------|
|[[WButton]]                |`renderAsLink`                |`@type`         |if `false` `@type` not set <a href="#user-content-n1" name="a1"><sup>1</sup></a> |
|[[WCheckBoxSelect]]        |`WCheckBoxSelect.Layout`      |`@layout`       |none      |
|[[WColumn]]                |`WColumn.Alignment`           |`@align`        |`WColumn.Alignment.LEFT` <a href="#user-content-n2" name="a2"><sup>2</sup></a> |
|[[WDefinitionList]]        |`WDefinitionList.Type`        |`@type`         |`WDefinitionList.Type.NORMAL` |
|[[WFieldLayout]]           |`layoutType`                  |`@layout`       |none      |
|[[WLink]]                  |`renderAsButton`              |`@type`         |if `false` `@type` not set <a href="#user-content-n3" name="a3"><sup>3</sup></a> |
|[[WList|WPanel ListLayout]]|`WList.Alignment`             |`@align`        |`WList.Alignment.LEFT` <a href="#user-content-n2" name="a4"><sup>2</sup></a> |
|[[WList|WPanel ListLayout]]|`WList.Type`                  |`@type`         | none     |
|[[WList|WPanel ListLayout]]|`WList.Separator`             |`@separator`    |`WList.Separator.NONE` |
|[[WMenu]]                  |`WMenu.Type`                  |`@type`         |none      |
|[[WPanel ColumnLayout]]    |`ColumnLayout.Alignment`      |`@align` <a href="#user-content-n4" name="a6"><sup>4</sup></a> |`ColumnLayout.Alignment.LEFT` <a href="#user-content-n2" name="a5"><sup>2</sup></a> |
|[[WPanel ListLayout]]      |`ListLayout.Alignment`        |`@align`        |`ListLayout.Alignment.LEFT` <a href="#user-content-n2" name="a7"><sup>2</sup></a> |
|[[WPanel ListLayout]]      |`ListLayout.Type`             |`@type`         |none      |
|[[WPanel ListLayout]]      |`ListLayout.Separator`        |`@separator`    |`ListLayout.Separator.NONE` |
|[[WMessageBox]]            |`WMessageBox.Type`            |`@type`         |none      |
|[[WPanel]]                 |`WPanel.Type`                 |`@type`         |`WPanel.Type.PLAIN` |
|[[WProgressBar]]           |`WProgressBar.ProgressBarType`|`@type`         |`WProgressBar.ProgressBarType.NORMAL` |
|[[WRadioButtonSelect]]     |`WRadioButtonSelect.Layout`   |`@layout`       |none      |
|[[WStyledText]]            |`WStyledText.Type`            |`@type`         | `WStyledText.Type.PLAIN` |
|[[WTable]]                 |`WTable.Type`                 |`@type`         | `WTable.Type.TABLE` |
|[[WTabSet]]                |`WTabSet.TabSetType`          |`@type`         | none      |

#### Example using properties

An example of this is [[WPanel]] which has a `Type` property. If the `Type` is set to `WPanel.Type.CHROME` then the [[WPanel]]'s outer element will have a class attribute which contains _at least_ `wc-panel chrome`; if, however, the `Type` is `WPanel.Type.PLAIN` the schema does not provide a token for that type and the panel's class attribute will be at least `wc-panel`.

## Sub-components

These are parts of a WComponent UI component which are not directly addressable in the Java API but which have a consistent output in the Java renderers. This includes such constructs as the layouts of [[WPanel]] (such as [[FlowLayout|WPanel FlowLayout]]).

| Sub-component                                                                                          | Class value     |
|--------------------------------------------------------------------------------------------------------|-----------------|
|[[WPanel BorderLayout]]                                                                                 |`wc-borderlayout`|
|The [[WPanel BorderLayout]] `NORTH` container                                                           |`wc-north`       |
|The [[WPanel BorderLayout]] `SOUTH` container                                                           |`wc-south`       |
|The [[WPanel BorderLayout]] `EAST` container                                                            |`wc-east`        |
|The [[WPanel BorderLayout]] `WEST` container                                                            |`wc-west`        |
|The [[WPanel BorderLayout]] `CENTER` container                                                          |`wc-center`      |
|[[WPanel ColumnLayout]]                                                                                 |`wc-columnlayout`|
|[[WPanel FlowLayout]]                                                                                   |`wc-flowlayout`  |
|[[WPanel GridLayout]]                                                                                   |`wc-gridlayout`  |
|[[WPanel ListLayout]]                                                                                   |`wc-listlayout`  |
|Wrapper for components added to [[WPanel ColumnLayout]], [[WPanel FlowLayout]] and [[WPanel GridLayout]]|`wc-cell`        |

## Class names not based on the XML schema

There are class values which are not based on element or attribute names from the XML schema. These values are generally not reliable as they do not derive from a part of the WComponents public API. It is intended that in the wcomponent-default theme, which forms the core for the transformed HTML for all other themes, these values will _always_ be prefixed `wc_` to differentiate them from the schema element based class values which are prefixed `wc-`.

### Common classes

A very small number of class values are applied in certain contexts where there is a known XML element with a particular name-based class value and other HTML artefacts which are not necessarily part of the XML input stream, and which in all cases have a different element name, but which do the same job. It _should be reasonably safe_ to use these classes in your selectors but their **support is not fixed** in stone.

| Types of component | Base WComponent | Additional WComponents | HTML class attribute value |
|--------------------|-----------------|------------------------|----------------------------|
| Rows               |[[WRow]]        | each 'row' in any [[WPanel ColumnLayout]], [[WPanel GridLayout]], [[WCheckBoxSelect]] with `WCheckBoxSelect.Layout.COLUMN`, [[WRadioButtonSelect]] with `WRadioButtonSelect.Layout.COLUMN`. |`wc-row` |
| Columns            |[[WColumn]]     | each 'column' in the components listed above. |`wc-column` |

### Utility classes

There are a small number of semi-private class values which are used to style similar artefacts. These differ from the above set as they do not get the class value based on a root element. It is _probably_ OK to use these classes for application-level styling.

|Types of component                     |HTML class attribute value|
|---------------------------------------|--------------------------|
|Lists with no bullet                   | `wc_list_nb`             |
|Buttons without a button appearance    |`wc_btn_nada`             |
|Buttons which have an iconic appearance|`wc_btn_icon`             |

#### Included libraries

WComponents after version 1.0.3 will ship with [Font Awesome](http://fontawesome.io) compatibility. Therefore all classes exposed by [Font Awesome](http://fontawesome.io) may be used. We recommend using [[WStyledText]] with `setHtmlClass("fa fa-icon-name")` as a simple means to add icons. These class values may also be used in [[WTemplate]] code. There is an example of this in the `wcomponents-examples` project.

We will add any other libraries here as support is added. Of course one can add any other library using [[WApplication]]`.setCssUrl(String url)`. So to use a CDN version of [Unsemantic](http://unsemantic.com) grid system (for example) one could:

``` java
// with WApplication application
application.addCssUrl("https://cdnjs.cloudflare.com/ajax/libs/unsemantic/1.0.3/unsemantic-grid-responsive.min.css");
```

Then use a [[WTemplate]] to set up your screen architecture and plonk WComponents' accessible UI controls into that layout.

### Other classes

There is a second group of class values which are applied to Components which have a common core of appearance or functionality. These values are used internally for styling or function and _we do not recommend_ relying on them for application-level customisation.

| Types of component | WComponents | HTML class attribute value |
|--------------------|-------------|----------------------------|
| All input and selection controls in a read-only state | See [[form controls|WComponent form controls#wcomponents which output labelable elements]] and [[complex controls|WComponent form controls#wcomponents which output complex form controls]] | `wc_ro` |
| Single checkable controls in a read-only state |[[WCheckBox]] and WRadioButton | `wc_ro_sel` |
| 'Multi' fields     |[[WMultiDropdown]], [[WMultiTextField]] | `wc_mfc`|
| Grouped checkable components |[[WCheckBoxSelect]], [[WRadioButtonSelect]] | `wc_chkgrp` |
| Lists with no bullet |[[WList|WPanel ListLayout]] or [[WPanel ListLayout]] with default Separator; most [[complex controls | WComponent form controls#wcomponents which output complex form controls]] when in a read-only state and have multiple values or selections. | `wc_list_nb` |
| left and right tabbed tabsets |[[WTabSet]] Type.LEFT and Type.RIGHT | `wc_tab_lr` |
| Buttons without a button appearance | Many components which generate button elements such as [[WTab]], [[WMenuItem]], [[WSubMenu]] | `wc_btn_nada` |
| Buttons which have an iconic appearance | Many components such as the buttons in [[WMultiSelectPair]] and the paginationbuttons in a [[WTable]] | `wc_btn_icon` |

There are a large number of class values we make up as we go along which constitute a more-or-less 'private' member equivalence. These all start `wc_` and **should not** be relied upon as part of application level customisations of CSS or JavaScript unless you have absolutely no other option.

# Use in CSS

You should note that WComponents only uses classes in CSS where a WAI-ARIA attribute is not available or leads to ambiguity or _excessive_ nesting. Therefore a simple class selector may not be sufficient to override some inbuilt CSS.

Where custom CSS is being used to add new rules then a simple class selector will suffice.

``` css
/* This rule probably won't work as the menu item color is usually set in
   theme based on nested attribute selectors. */
.wc-menuitem {
  color: red;
}
/* whereas ... */
/* This probably will work because font-size is not generally set at this
   level. */
.wc-menuitem {
  font-size: 2em;
}
```

# Use in JavaScript

WComponents UI control JavaScript is based on WAI-ARIA attributes where available. In the unlikely case that theme functionality is to be overridden in a specific application the control in question should, where possible, be obtained by requiring the theme controller class and using its getWidget() method. The custom behaviour may then be applied by using this Widget directly or, where the new functionality is only to be applied to a specific instance of the component, by extending this Widget with the custom class attribute value. A rather empty example of this is shown below:

``` javascript
require(["wc/ui/controller"],
    function (controller) {
        "use strict";

        function MyNewController () {
            var ctrlWidget = controller.getWidget(),
               myNewWidget = ctrlWidget.extend("my-custom-class-name");

            this.somePublicMethod = function(args) {
                // do stuff
            };

            function somePrivateMethod(args) {
                //do stuff
            }

            // etc
        }
        // etc
        return new MyNewController();
    }
);
```

# Related topics

* [[Adding custom CSS]]
* [[WComponents HTML class property]]]]

# Notes

1. <a name="n1">When</a> [[WButton]] has `renderAsLink == true` then the class value output includes `wc_btn_link`. <a href="#user-content-a1">Back to WButton properties</a>.
2. <a name="n2">When</a> a container supports an Alignment and the `@align` attribute is not set in the XML then the default alignment of the theme locale is used. In wcomponents-theme this is `left` and the value `left` is included in the container's outer element's class attribute.
  * <a href="#user-content-a2">Back to WColumn properties</a>
  * <a href="#user-content-a4">Back to WList properties</a>
  * <a href="#user-content-a5">Back to ColumnLayout properties</a>.
  * <a href="#user-content-a7">Back to ListLayout properties</a>.
3. <a name="n3">When</a> [[WLink]] has `renderAsButton == true` the output element is a button and no additional class is used. When [[WLink]] has `renderAsButton == false` but the output element is a button element for other reasons then the class value output includes `wc_btn_link`. <a href="#user-content-a3">Back to WLink properties</a>.
4. <a name="n4">The</a> [[WPanel ColumnLayout]] @align attribute is attached to the column sub-components. <a href="#user-content-a6">Back to ColumnLayout properties</a>.