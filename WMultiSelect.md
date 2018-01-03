**WMultiSelect** is a component for creating a multi-select list control. WMultiSelect is almost identical to [[WSingleSelect]].

WMultiSelect allows for [[implicit null selection|WComponents null selection]] (unlike [[WDropdown]] or [[WRadioButtonSelect]]).

- [Why use WMultiSelect](#why-use-wmultiselect)
  - [When not to use](#when-not-to-use)
- [Creating WMultiSelect](#creating-wmultiselect)
  - [Cacheable options and performance](#cacheable-options-and-performance)
  - [Setting selections](#setting-selections)
- [Accessibility](#accessibility)
  - [Use without a mouse](#use-without-a-mouse)
    - [Type-ahead](#type-ahead)
  - [Labeling](#labeling)
    - [Exposing constraints](#exposing-constraints)
  - [Setting a toolTip](#setting-a-tooltip)
  - [Additional labelling text](#additional-labelling-text)
  - [Access Keys](#access-keys)
  - [Default focus](#default-focus)
  - [Submit on change](#submit-on-change)
- [Selection constraints](#selection-constraints)
  - [Mandatory selection](#mandatory-selection)
  - [Minimum selection](#minimum-selection)
  - [Maximum selections](#maximum-selections)
    - [Enforcing single selection](#enforcing-single-selection)
- [Appearance](#appearance)
  - [Adjusting the appearance](#adjusting-the-appearance)
- [HTML output](#html-output)
- [Read-only](#read-only)
- [Disabling](#disabling)
- [Hiding](#hiding)
- [Custom design and behaviour](#custom-design-and-behaviour)
- [Related components](#related-components)
  - [Alternative multi selection components](#alternative-multi-selection-components)
- [Further information](#further-information)

## Why use WMultiSelect

WMultiSelect allows a user to select zero or more options from a list of (potentially grouped) options. WMultiSelect is a common UI artefact and is moderately easy for people to use on a variety of platforms. It provides the best user experience for selecting zero to several options from a small to moderate list of options.

WMultiSelect may be the best option for mobile web.

### When not to use

WMultiSelect uses a built-in UI widget and is usable on all platforms. Some users may have difficulty selecting non-contiguous options and a large set of options may make it difficult for a user to keep abreast of their selections.

Applications which do not have a user base which includes iOS users may find [[WMultiSelectPair]] can be a better user experience for selecting non-contiguous options from a moderate to large list.

## Creating WMultiSelect

There are four constructors for WMultiSelect. The default constructor will create a WMultiSelect with no options. A WMultiSelect may also be created with default options based on a List, Object Array or table Object.

``` java
// default constructor - no options
WMultiSelect field = new WMultiSelect();

// creating a WMultiSelect using a named table
field = new WMultiSelect(TABLE_NAME);
```

### Cacheable options and performance

The performance of WMultiSelects (or other list-based selection components such as [[WSingleSelect]] and [[WDropdown]]) which share a common list of selectable options can be significantly improved by specifying that the options be supplied using a [[caching data list|DataList]].

### Setting selections

WMultiSelect may have one or more options selected by default. This would normally be determined by the current application state or data read from a database but may be set manually.

The selected option(s) are set using a List.

``` java
// With WMultiSelect field which has options from a List `optionList`
// set the second option as selected. Why? this is just a wiki example!
List selected = new ArrayList<>();
// Using get(index) is just for show - normally one would have a
// sensible way to get a selected option.
selected.add(optionList.get(1));
// ... could obviously add others ...
field.setSelected(selected);
```

## Accessibility

Each option in a WMultiSelect must be a string which indicates, to the user, the option being selected. This means the options' values **must** be understandable such as "apple", "banana", "cumquat" rather than representational of application data such as `0`, `1`, `2`.

### Use without a mouse

When in an interactive mode WMultiSelect will use the browser's native select element which should be the optimum tool for this type of selection for all common assistive technologies.

#### Type-ahead

When a WMultiSelect has focus typing will result in an attempt to match the keys pressed to an option. This used front-of-string matching in early version of WComponents but from 1.4 onwards allows for in-string matching of the text value of an option.

### Labeling

All WMultiSelects in a UI must be associated with a label or otherwise have their usage and intent exposed to all users. This may be done using (in order of preference):

- [[WLabel]] or by using the component in a [[WField]] (preferred) this is required if the label must be visible in the
UI; or
- using the [[toolTip|WComponents toolTip property]] property if the label does not have to be visible in the UI; or
- using the [[accessibleText|WComponents accessibleText property]] property of WMultiSelect.

When designing a UI containing a WMultiSelect the [[WLabel]] **must** be placed immediately **before or above** the control.

```java
// If WFieldLayout is not used then the label must precede the control
WMultiSelect field = new WMultiSelect();
WLabel selectLabel = new WLabel("Select something", field);
// ...
add(selectLabel);
add(field);
```

A WMultiSelect which is _not_ appropriately labelled may display an [[unlabelled control warning|unlabelled inputs]].

#### Exposing constraints

If the WMultiSelect has [selection constraints] then there **must** be an indication of these constraints somewhere in the UI and available to all users. The appropriate place for this information is in the [[WLabel]] hint.

If the control is [mandatory] this indication is automatically generated within the legend element and the legend (if visible) and pseudo-label (if present) are both decorated accordingly.

### Setting a toolTip

See [[toolTip|WComponents toolTip property]]. A WMultiSelect may use the toolTip property if it is not possible to include a label in the UI. This should be a last resort.

```java
// with WMultiSelect field
field.setToolTip("Some further context to this selection.");
```

### Additional labelling text

WMultiSelect may have [[accessible text|WComponents accessibleText property]] applied as information additional to the visible label text. This should be used with care and restraint as it may result in less accessible applications.

```java
// with WMultiSelect field
field.setAccessibleText("Some further context to this selection.");
```

### Access Keys

A [[WLabel]] for a WMultiSelect may be given an [[access key|Using access keys]] to provide rapid keyboard access.

### Default focus

A WMultiSelect in an enabled, interactive state may be set as the default focus point for a page. If this is specified it **must** comply with accessibility principles regarding focus and not put users into a position where they may skip content required for full understanding of the current view. See [[Setting focus]] for more information.

### Submit on change

Up to and including WComponents 1.4.x WMultiSelect supported the notion of [[SubmitOnChange]]. This should be avoided as much as possible.

## Selection constraints

### Mandatory selection

A WMultiSelect may be marked as being a mandatory field in the UI. The primary indicator of this is the presence of the required attribute on the HTML select element. The [[WLabel]] for the component is decorated with a visual indicator that the component is mandatory as a secondary indicator.

``` java
// make WMultiSelect `field` mandatory
field.setMandatory(true);
```

### Minimum selection

The minimum number of selected options which constitutes a valid selection, **if any selection is made at all** may be set on any WMultiSelect in an interactive state.

This property is set as an integer. It should not be specified as 1; if the component must have a selection then the [mandatory] state should be used, if the component is optional and the minimum number of selections, if any are made, is 1 then setting the min property is superfluous and merely adds unnecessary testing overhead. If this property is set then the minimum number of options which are to be selected should be indicated in the [[WLabel]] for the component. This could be done in the label text or as a [[label hint|WLabel#hints]].

``` java
// with WMultiSelect `field`
field.setMinSelect(3);
// set the label hint...
fieldLabel.setHint("select at least three options");
```

Setting a minimum number of selected options **will not automatically make the component mandatory**. The number selected is validated only if the user has made a selection. To make a component mandatory use the [mandatory] state. These may be used in conjunction to enforce a required minimum selection by the user.

### Maximum selections

The maximum number of selected options which constitutes a valid selection may be set on any WMultiSelect in an interactive state. If set then an indication of this should be included in the component's [[WLabel]].

``` java
// with WMultiSelect `field`
field.setMaxSelect(3);
// set the label hint...
fieldLabel.setHint("select no more than least three options");
```

#### Enforcing single selection

It is _usually_ inappropriate to use a WMultiSelect with its maximum allowed selections set to one. For this purpose [[WSingleSelect]] or [[WDropdown]] may be more appropriate. There is an edge case where this could be useful: if a selection is optional and it is desired that the user be able to deselect a selected option then WMultiSelect will allow this. [[WSingleSelect]] allows for no selection until a selection is made but once made the selection can be changed but not removed. [[WDropdown]] does not allow for no selection. This is a very contrived use-case.

## Appearance

WMultiSelect outputs a browser-determined HTML `select` element with the `multiple` attribute set. Its appearance is determined by the user agent. The illustrations in this document were all created using Google Chrome on OS X.

- WMultiSelect and [[WSingleSelect]] are identical with no (or one) selection

  ![Typical select](img/WSingleSelect.png)

- WMultiSelect with several selected options

  ![Typical multiple select](img/WMultiSelect-selected.png)

### Adjusting the appearance

The only appearance option is the number of rows to show in the select (i.e. the height of the component). If this is not set it is determined by the browser and is commonly **4 rows**. Note that this constraint is **not** applied when the component is in a [read-only] state and is not implemented by Apple in iOS for reasons known only to them.

``` java
// with WMultiSelect `field`
// set 12 visible rows
field.setRows(12);
```

The minimum allowed rows is 2 which was determined to remove usability problems which occur if only one row is specified.

- WMultiSelect with size 10

  ![select with size 10](img/WSingleSelect-size-10.png)

- WMultiSelect with size 1 (no longer possible in WComponents)

  ![multiple select size 1](img/WMultiSelect-size-1.png)

The width of a WMultiSelect is determined by the visible width of the characters in its longest option. This width may be constrained by the component's container, for example by a [[WColumn]] width or an `inputWidth` setting on a [[WField]].

Other [customisations are available][customisations] within an individual application.

## HTML output

WMultiSelect outputs a HTML [select] element. This is a labelable, interactive form-bound control and may not be placed in any context which forbids this content type. WMultiSelect has the HTML [select] element's `multiple` attribute set.

When in a [read-only] state the WMultiSelect's selected options are output in a [HTML ul element][ul]. Only the selected options (if any) are output.

## Read-only

The read-only state changes the output rendering of the component so that it appears as a appears as text output of the value(s) of the selected options. The control is not able to be interacted with by the user and does not return any value back to the application. WMultiSelect will output a list of all selected values.

- A WMultiSelect in the read-only state

  ![read only multi-select with selections](img/WMultiSelect-ro.png)

When in a read-only state the component may be the target of a [[WSubordinateControl]] or [[WAjaxControl]]. If it is the target of an AJAX action its state may be changed to remove the read-only setting.

## Disabling

WMultiSelect may be disabled on page load. When disabled the component will not respond to user input or interaction. This property may be used in conjunction with [[WSubordinateControl]] controls to enable or disable content without making another server call.

The selected state of all options in this case is the same as if they were all deselected. This is important: a disabled  WMultiSelect **has no selections**.

- A disabled WMultiSelect with no selections

  ![disabled select](img/WSingleSelect-disabled.png)

- A disabled WMultiSelect with no selections

  ![disabled select with selections](img/WMultiSelect-selected-disabled.png)

A WMultiSelect should not be output in a disabled state if the intent is to not allow the user to enable the control through the use of a [[WSubordinateControl]]. In this case it is more appropriate to use a [read-only] state.

## Hiding

WMultiSelect may be hidden on page load. When hidden the component is not available to any compliant user agent. It is present in the source and is not obscured in any way. This property is determined by a [[WSubordinateControl]]. When a WMultiSelect is hidden a [[WLabel]] associated with it is also hidden.

## Custom design and behaviour

WMultiSelect's limited palate of appearance options are designed to ensure a high degree of consistency, accessibility and usability. The design and even behaviour of WMultiSelect may be amended on an instance-by instance or application-by-application basis using [[custom CSS|Adding custom CSS]] and/or [[custom JavaScipt|Adding custom JavaScript]]. This display/behaviour is then attached to a class-name added using the htmlClass property. For more information see [[WComponents HTML class property]].

```java
WMultiSelect field = new WMultiSelect();
// to set class attribute values on the HTML output
field.setHtmlClass("myMagicClass anotherMagicClass");
```

## Related components

- [[WSingleSelect]]
- [[WComponent form controls]]

### Alternative multi selection components

- [[WCheckBoxSelect]]
- [[WMultiDropdown]]
- [[WMultiSelectPair]]
- [[WTree]]

## Further information

- [JavaDoc];
- [HTML Specification][select];
- [[List of WComponents]].

<!-- internal links -->
[customisations]: #custom-design-and-behaviour
[mandatory]: #mandatory-selection
[read-only]: #read-only
[selection constraints]: #selection-constraints

<!-- external links -->
[JavaDoc]: https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WMultiSelect.html
[select]: https://html.spec.whatwg.org/multipage/forms.html#the-select-element
[ul]: https://html.spec.whatwg.org/multipage/grouping-content.html#the-ul-element
