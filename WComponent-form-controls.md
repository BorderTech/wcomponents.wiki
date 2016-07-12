The WComponents listed on this page will output at least one HTML element which has a category including form-associated.

<!-- TOC depthFrom:2 depthTo:3 withLinks:1 updateOnSave:0 orderedList:0 -->

- [interactive state](#interactive-state)
- [WComponents which output labelable elements](#wcomponents-which-output-labelable-elements)
- [WComponents which output complex form controls](#wcomponents-which-output-complex-form-controls)
- [WComponents which must not include interactive form controls](#wcomponents-which-must-not-include-interactive-form-controls)
- [Selection components](#selection-components)
	- [Single select controls](#single-select-controls)
	- [Multi-select controls](#multi-select-controls)
- [Further information](#further-information)

<!-- /TOC -->

##interactive state

Most WComponents which output a form control have a `readOnly` property. If this property is set true then the output will be a static, non-interactive rendering of the content of that component. These alternate renderings are explained in each component's documentation.

## WComponents which output labelable elements

Any use of any of the components in this list must be accompanied by an associated label unless indicated otherwise. A label is associated with a WComponent through the use of [[WLabel]] (preferred) or the component's `toolTip` property.

* WComponents which output buttons (none of these should be associated with a [[WLabel]] as they are self-labelling)
    * [[WButton]] for creating submit buttons or AJAX triggers.
    * [[WCancelButton|WButton]] for creating cancel buttons with customisable warning messages if the current screen or server process has uncommitted changes.
   * [[WConfirmButton|Wbutton]] for creating submit buttons (or AJAX triggers) with a customisable message to allow the user to confirm or cancel the action.
   * [[WPrintButton]] for creating print buttons.
* [[WCheckBox]] for making check boxes
* [[WFileWidget]] for making a single file upload tool
* [[WDropdown]] for making a single select dropdown selection component
* [[WSingleSelect]] is for making a single select list box with a height (in rows)
* [[WMultiSelect|WSingleSelect]] is for making a multiple select list box with a height (in rows)
* [[WTextField]] for making simple single line text input fields
* [[WEmailField]] for making email address specific input fields
* [[WPasswordField]] for making password fields
* [[WProgressBar]] for making progress indicators
* [[WNumberField]] for making numeric input fields
* [[WPhoneNumberField]] for making telephone number specific input fields
* [[WTextArea]] for making multi line text input fields (unless in rich-text mode)

## WComponents which output complex form controls

The following components output a HTML tree which includes form controls at some level of nesting. All of these components also output a HTML element which is not phrasing content, usually as the root of the output tree. Therefore none of these components may be used in situations where only phrasing content is permitted. Although these WComponents do not output a labelable element they must still be associated with a [[WLabel]] (unless specified otherwise below) and the framework takes care of ensuring the correct semantic HTML is used and accessibility requirements are met.

* [[WCheckBoxSelect]] for making a group of check boxes from a list of options.
* [[WDateField]] for making a date input field and its associated calendar picker.
* [[WMultiFileWidget|WFileWidget]] for making a multi-file upload tool.
* [[WMultiDropdown]] is for making a group of associated drop down single select components which can be used to select 1..n of n options.
* [[WMultiTextField]] is for making a group of text inputs which are dynamically added to the UI by the user as new inputs are needed.
* [[WMultiSelectPair]] is a multiple select tool for selecting 0..n of n components from a list using two side-by-side list boxes. This component also has options for the user to be able to change the order of the selected options.
* [[WPartialDateField]] for making a control to select any combination of a date, month and year without constraining the user to entering an actual date.
* [[WShuffler]] is a tool for user determined ordering of a list of options.
* [[WTextArea]] in rich text mode is a tool for entering complex text (HTML) content.
* [[WTree]] is a selection tool which may be single _or_ multi-select. It should not be associated with a [[WLabel]] but it _may_ be the only form control inside a [[WFieldSet]]. It _may_ be the sole content beneath a [[WHeading]] or be the only content of a [[WSection]].

## WComponents which must not include interactive form controls

The following WComponents are able to accept other components as content but which may not contain any of the form bound controls listed on this page.

* the [[title component|WDecoratedLabel]] of a WSubMenu;
* the [[title component|WDecoratedLabel]] of a WMenuItem;
* the [[title component|WDecoratedLabel]] of a WTab;
* [[WLabel]] (with a specific exception described in that document).

In addition the [[title component|WDecoratedLabel]] of a [[WCollapsible]] and the [[title component|WDecoratedLabel]] of a WFieldSet may contain labelable form controls but not complex form controls. It is recommended that these labeling elements should not contain any interactive control due to issues which may arise from ambiguity of interaction.

## Selection components

### Single select controls

These WComponents are used to select 1 of n options. Some may allow [[implicit null selection|WComponents null selection]] and therefore are able to select 0-1 of n options.

* [[WDropdown]];
* [[WSingleSelect]] (supports [[implicit null selection|WComponents null selection]]);
* [[WRadioButtonSelect]] (supports [[implicit null selection|WComponents null selection]] unless the user interacts with the [[WRadioButtonSelect]]);
* a group of [[WRadioButton]]s (supports [[implicit null selection|WComponents null selection]] unless the user interacts with any individual [[WRadioButton]]); and
* [[WTree]] when not multi-selectable (supports [[implicit null selection|WComponents null selection]]).

### Multi-select controls

These WComponents are used to select 0..n of n options. Some may not allow [[implicit null selection|WComponents null selection]] and therefore are used to select 1..n of n options.

* [[WCheckBox]] (as a group of [[WCheckBox]] components);
* [[WCheckBoxSelect]];
* [[WMultiDropdown]] (does not support [[implicit null selection|WComponents null selection]]);
* [[WMultiSelect|WSingleSelect]];
* [[WMultiSelectPair]]; and
* [[WTree]] when multi-selectable.

## Further information

* [[List of WComponents]]
* [[WComponent content models]]
