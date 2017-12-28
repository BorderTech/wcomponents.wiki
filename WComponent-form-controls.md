The WComponents listed on this page will output at least one HTML element which has a [category] including [form-associated element].

Most WComponents which output a form control have a read-only state. When in this state the output will be a static, non-interactive rendering of the content of that component. These alternate renderings are explained in each component's documentation. This document only refers to input components which are **not** in a read-only state.

## Contents
- [Contents](#contents)
- [Accessibility](#accessibility)
- [Map](#map)
    - [To get simple input](#to-get-simple-input)
    - [To get selection tool](#to-get-selection-tool)
- [WComponents which output labelable elements](#wcomponents-which-output-labelable-elements)
    - [WComponents which output buttons](#wcomponents-which-output-buttons)
- [WComponents which output complex form controls](#wcomponents-which-output-complex-form-controls)
- [Selection components](#selection-components)
    - [Single select controls](#single-select-controls)
    - [Multi-select controls](#multi-select-controls)
- [Further information](#further-information)


## Accessibility

The ability to produce accessible applications is a primary concern of WComponents. We make as much use of native form controls as possible and also prefer to apply minimal styling. This may make them less exciting but it also makes it more likely that more users will have no difficulty using an applications - especially those not using a mouse. It is **strongly** recommended that you one becomes familiar with the techniques for meeting WCAG 2.0 such as [G202: Ensuring keyboard control for all functionality][G202] and [H91: Using HTML form controls and links][H91].

None of these components may be added to any container [[component which must not include interactive form controls|WComponent content models#components-which-must-not-include-interactive-controls]].

## Map

### To get simple input

| To get a ...                        | Use this WComponent   |
|-------------------------------------|-----------------------|
| Text input                          | [[WTextField]]        |
| Multi-line text input / `textarea`  | [[WTextArea]]         |
| Password input                      | [[WPasswordField]]    |
| Email input                         | [[WEmailField]]       |
| Number input                        | [[WNumberField]]      |
| Date input                          | [[WDateField]]        |
| Telephone number input              | [[WPhoneNumberField]] |
| File upload                         | [[WMultiFileWidget]]  |

### To get selection tool

| To get a ...                                 | Use this WComponent            |
|----------------------------------------------|--------------------------------|
| Check box                                    | [[WCheckBox]]                  |
| Set of related check boxes                   | [[WCheckBoxSelect]]            |
| Radio button                                 | [[WRadioButton]]               |
| Set of related radio buttons                 | [[WRadioButtonSelect]]         |
| Single select list / dropdown / `select`     | [[WDropdown]]                  |
| Multi-line single select list / `select`     | [[WSingleSelect]]              |
| Multi-select list / `select` with `multiple` | [[WMultiSelect]] |
| Side-by-side multi selection                 | [[WMultiSelectPair]]           |
| Selectable tree similar to "finder"          | [[WTree]]                      |

See [Selection components](#selection-components) for all selection tools.

## WComponents which output labelable elements

Any use of any of the components in this list must be accompanied by an associated label unless indicated otherwise. A label is associated with a WComponent through the use of [[WLabel]] (preferred) or the component's [[toolTip|WComponents toolTip property]] or [[accessibleText property|WComponents accessibleText property]] (where available).

- [[WCheckBox]]
- [[WFileWidget]]
- [[WDropdown]]
- [[WSingleSelect]]
- [[WMultiSelect]]
- [[WTextField]]
- [[WEmailField]]
- [[WPasswordField]]
- [[WProgressBar]]
- [[WNumberField]]
- [[WPhoneNumberField]]
- [[WTextArea]] (unless in rich-text mode)

### WComponents which output buttons

Buttons are [labelable elements] but should generally not be associated with a label element as they are usually self-labelling. It is, therefore, recommended that none of these should be associated with a [[WLabel]].

- [[WButton]]
- [[WCancelButton|WButton]]
- [[WConfirmButton|Wbutton]]
- [[WPrintButton]]
- [[WToggleButton]]

## WComponents which output complex form controls

The following components output a HTML tree which includes form controls at some level of nesting. All of these components also output a HTML element which is not phrasing content, usually as the root of the output tree. Therefore none of these components may be used in situations where only phrasing content is permitted. Although these WComponents do not output a labelable element they **must** be associated with a [[WLabel]] (unless specified otherwise below) and the framework takes care of ensuring the correct semantic HTML is used and [accessibility requirements][H71] are met.

- [[WCheckBoxSelect]]
- [[WDateField]]
- [[WMultiFileWidget]]
- [[WMultiDropdown]]
- [[WMultiTextField]]
- [[WMultiSelectPair]]
- [[WPartialDateField]]
- [[WShuffler]]
- [[WTextArea]] (in rich text mode)
- [[WTree]] **Note** that [[WTree]] should not usually be associated with a [[WLabel]] but it _may_ be the only form control inside a [[WFieldSet]], it _may_ be the sole content beneath a [[WHeading]] or be the only content of a [[WSection]].

## Selection components

### Single select controls

These WComponents are used to select `1 of n` options. Some may allow [[implicit null selection|WComponents null selection]] and therefore are able to select `0-1 of n` options.

- [[WDropdown]];
- [[WSingleSelect]] (supports [[implicit null selection|WComponents null selection]]);
- [[WRadioButtonSelect]] (supports [[implicit null selection|WComponents null selection]] unless the user interacts with the [[WRadioButtonSelect]]);
- a group of [[WRadioButton]]s (supports [[implicit null selection|WComponents null selection]] unless the user interacts with any individual [[WRadioButton]]);
- [[WTree]] when not multi-selectable (supports [[implicit null selection|WComponents null selection]]); and
- [[WToggleButton]].

### Multi-select controls

These WComponents are used to select `0..n of n` options. Some may not allow [[implicit null selection|WComponents null selection]] and therefore are used to select `1..n of n` options.

- [[WCheckBox]] (as a group of [[WCheckBox]] components);
- [[WCheckBoxSelect]];
- [[WMultiDropdown]] (does not support [[implicit null selection|WComponents null selection]]);
- [[WMultiSelect]];
- [[WMultiSelectPair]]; and
- [[WTree]] when multi-selectable.

## Further information

- [[WComponent content models]]
- [WCAG 2.0 G202][G202]
- [WCAG 2.0 H71][H71]
- [WCAG 2.0 H91][H91]
- [[List of WComponents]]

[category]: https://html.spec.whatwg.org/multipage/dom.html#concept-element-categories
[form-associated element]: https://html.spec.whatwg.org/multipage/forms.html#form-associated-element
[G202]: https://www.w3.org/TR/WCAG20-TECHS/G202.html
[H91]: https://www.w3.org/TR/WCAG20-TECHS/H91.html
[H71]: https://www.w3.org/TR/WCAG20-TECHS/H71.html
[labelable elements]: https://html.spec.whatwg.org/multipage/forms.html#category-label
