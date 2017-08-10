The WComponents listed on this page will output at least one HTML element which has a
[category](https://html.spec.whatwg.org/multipage/dom.html#concept-element-categories) including
[form-associated element](https://html.spec.whatwg.org/multipage/forms.html#form-associated-element).

Most WComponents which output a form control have a read-only state. When in this state the output
will be a static, non-interactive rendering of the content of that component. These alternate
renderings are explained in each component's documentation. This document only refers to input
components which are **not** in a read-only state.

<!-- TOC depthFrom:2 depthTo:4 withLinks:1 updateOnSave:0 orderedList:0 -->

- [Accessibility](#accessibility)
- [Map](#map)
  - [To get simple input](#to-get-simple-input)
  - [To get selection tool](#to-get-selection-tool)
- [WComponents which output labelable elements](#wcomponents-which-output-labelable-elements)
  - [WComponents which output buttons](#wcomponents-which-output-buttons)
- [WComponents which output complex form controls](#wcomponents-which-output-complex-form-controls)
- [WComponents which must not include interactive form controls](#wcomponents-which-must-not-include-interactive-form-controls)
- [Selection components](#selection-components)
  - [Single select controls](#single-select-controls)
  - [Multi-select controls](#multi-select-controls)
- [Further information](#further-information)

<!-- /TOC -->

## Accessibility

The ability to produce accessible applications is a primary concern of WComponents. We make as much
use of native form controls as possible and also prefer to apply minimal styling. This may make them
less exciting but it also makes it more likely that more users will have no difficulty using an
applications - especially those not using a mouse.

It is **strongly** recommended that you one becomes familiar with the techniques for meeting
WCAG 2.0 such as [G202: Ensuring keyboard control for all functionality](https://www.w3.org/TR/WCAG20-TECHS/G202.html)
and [H91: Using HTML form controls and links](https://www.w3.org/TR/WCAG20-TECHS/H91.html)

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
| Multi-select list / `select` with `multiple` | [[WMultiSelect|WSingleSelect]] |
| Side-by-side multi selection                 | [[WMultiSelectPair]]           |
| Selectable tree similar to "finder"          | [[WTree]]                      |

See [Selection components](#selection-components) for all selection tools.

## WComponents which output labelable elements

Any use of any of the components in this list must be accompanied by an associated label unless
indicated otherwise. A label is associated with a WComponent through the use of [[WLabel]]
(preferred) or the component's [[`toolTip`|WComponents toolTip property]] or [[`accessibleText` property|WCompoennts accessibleText property]] (where available).

- [[WCheckBox]]
- [[WFileWidget]]
- [[WDropdown]]
- [[WSingleSelect]]
- [[WMultiSelect|WSingleSelect]]
- [[WTextField]]
- [[WEmailField]]
- [[WPasswordField]]
- [[WProgressBar]]
- [[WNumberField]]
- [[WPhoneNumberField]]
- [[WTextArea]] (unless in rich-text mode)

### WComponents which output buttons

Buttons are [labelable elements](https://html.spec.whatwg.org/multipage/forms.html#category-label)
but should generally not be associated with a label element as they are usually self-labelling.
It is, therefore, recommended that none of these should be associated with a [[WLabel]].

- [[WButton]]
- [[WCancelButton|WButton]]
- [[WConfirmButton|Wbutton]]
- [[WPrintButton]]
- [[WToggleButton]]

## WComponents which output complex form controls

The following components output a HTML tree which includes form controls at some level of nesting.
All of these components also output a HTML element which is not phrasing content, usually as the
root of the output tree. Therefore none of these components may be used in situations where only
phrasing content is permitted. Although these WComponents do not output a labelable element they
**must** be associated with a [[WLabel]] (unless specified otherwise below) and the framework takes
care of ensuring the correct semantic HTML is used and
[accessibility requirements](https://www.w3.org/TR/WCAG20-TECHS/H71.html) are met.

- [[WCheckBoxSelect]]
- [[WDateField]]
- [[WMultiFileWidget]]
- [[WMultiDropdown]]
- [[WMultiTextField]]
- [[WMultiSelectPair]]
- [[WPartialDateField]]
- [[WShuffler]]
- [[WTextArea]] (in rich text mode)
- [[WTree]]

**Note** that [[WTree]] should not be associated with a [[WLabel]] but it _may_ be the only form
control inside a [[WFieldSet]]. It _may_ be the sole content beneath a [[WHeading]] or be the only
content of a [[WSection]].

## WComponents which must not include interactive form controls

The following WComponents are able to accept other components as content but which may not contain
any of the form bound controls listed on this page.

- the [[title component|WDecoratedLabel]] of a [[WSubMenu]];
- the [[title component|WDecoratedLabel]] of a [[WMenuItem]];
- the [[title component|WDecoratedLabel]] of a [[WTab]];
- [[WLabel]] (with a specific exception described in that document).

In addition the [[title component|WDecoratedLabel]] of a [[WCollapsible]] and the
[[title component|WDecoratedLabel]] of a [[WFieldSet]] may contain labelable form controls but not
complex form controls. It is recommended that these labeling elements should not contain any
interactive control due to issues which may arise from ambiguity of interaction.

## Selection components

### Single select controls

These WComponents are used to select `1 of n` options. Some may allow
[[implicit null selection|WComponents null selection]] and therefore are able to select `0-1 of n`
options.

- [[WDropdown]];
- [[WSingleSelect]] (supports [[implicit null selection|WComponents null selection]]);
- [[WRadioButtonSelect]] (supports [[implicit null selection|WComponents null selection]] unless
  the user interacts with the [[WRadioButtonSelect]]);
- a group of [[WRadioButton]]s (supports [[implicit null selection|WComponents null selection]]
  unless the user interacts with any individual [[WRadioButton]]);
- [[WTree]] when not multi-selectable (supports [[implicit null selection|WComponents null selection]]); and
- [[WToggleButton]].

### Multi-select controls

These WComponents are used to select `0..n of n` options. Some may not allow
[[implicit null selection|WComponents null selection]] and therefore are used to select `1..n of n`
options.

- [[WCheckBox]] (as a group of [[WCheckBox]] components);
- [[WCheckBoxSelect]];
- [[WMultiDropdown]] (does not support [[implicit null selection|WComponents null selection]]);
- [[WMultiSelect|WSingleSelect]];
- [[WMultiSelectPair]]; and
- [[WTree]] when multi-selectable.

## Further information

- [[List of WComponents]]
- [[WComponent content models]]
