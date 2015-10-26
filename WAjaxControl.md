WAjaxControl provides a mechanism to link a UI control to an asynchronous server request. It does not have a UI artefact itself, it is used to tell the UI that a particular component will trigger an AJAX action and which UI components are the AJAX action's targets.

A WAjaxControl is associated with a single trigger component but may have one or more target components.

## Trigger components

WComponents which are able to trigger a WAjaxControl implement the AjaxControl interface so the best reference for determining those controls is the Javadoc for com.github.bordertech.wcomponents.AjaxTrigger. The following is a precis for UI designers.

The following components are able to be the control component of a WAjaxControl (i.e. they will cause an AJAX action). The action is triggered on change unless specified otherwise:

* [[WButton]] action triggered on click;
* [[WCheckBox]] action triggered on click as the change event is at a time which reduces usability;
* [[WCheckBoxSelect]] action triggered on click as the change event is at a time which reduces usability;
* [[WDateField]];
* [[WDropdown]];
* [[WEmailField]];
* [[WMenuItem]] action triggered on click;
* [[WMultiDropdown]] action triggered on change of selection of existing option(s), add new option and remove option(s);
* [[WMultiFileWidget]];
* [[WMultiSelect]];
* [[WMultiSelectPair]] action triggered on change of selected option(s);
* [[WMultiTextField]] action triggered on change of value of an existing option; add new option and remove option(s);
* [[WNumberField]];
* [[WPartialDateField]];
* [[WPasswordField]];
* [[WPhoneNumberField]];
* [[WRadioButton]] action triggered on click as the change event is at a time which reduces usability;
* [[WRadioButtonSelect]];
* [[WShuffler]] action triggered on change of order of options;
* [[WSingleSelect]];
* [[WTextArea]]; and
* [[WTextField]].

Note: it is expected that [[WTab]] and [[WSubMenu]] may become controllers for WAjaxControl in the near future

## Target components

Any WComponent which implements the AjaxTarget interface may be a target component of a WAjaxControl. This is an extensive list which includes:
* all input components;
* [[WApplication]];
* [[WAudio]];
* [[WButton]];
* [[WCollapsible]];
* [[WCollapsibleToggle]];
* [[WColumn]];
* [[WDecoratedLabel]];
* [[WDefinitionList]];
* [[WDialog]];
* [[WFigure]];
* [[WList]];
* [[WMenu]];
* [[WMessageBox]];
* [[WMessages]];
* [[WRow]];
* [[WSection]];
* [[WSelectToggle]];
* [[WTable]];
* [[WTabSet]]; and
* [[WVideo]].

## Components which are intrinsic Ajax controllers

Some container WComponents are interactive containers or containers which have the ability to retrieve or update their content asynchronously without needing an explicit WAjaxControl. These components are described in [[Ajax modes]].