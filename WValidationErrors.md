WValidationErrors is a component for reporting input errors to users. The errors are generally automatically generated but custom messages are able to be specified. An error message must be a simple string.

## UI Artefacts

WValidationErrors causes two UI artefacts.

1. A message box containing all of the error messages as links to the components in an error state is output. This is output at the point at which the WValidationErrors component is added to the UI. This should generally be at the top of the main input section or the part of the form being validated. This is visually and structurally identical to a [[WMessageBox]] of type `ERROR`. It outputs non-phrasing content so must not be placed in [[WComponents which must only contain phrasing content|WComponent content models#components-which-must-not-include-interactive-controls]].

  ![A screenshot of a WValidationErrors message box](img/WValidationErrors.png)

2. The second UI artifact is an in context error message attached to the WComponent which is in an error state. This repeats the error message without it being wrapped in a link. This message is a span element is placed in one of three places:
  * for [[WComponents which output a compound form control|WComponent form controls]], [[WFieldSet]], [[WMenu]] or [[WTable]] the error message is placed as the last item within the components outer wrapper element;
  * for [[WCheckBox]] and [[WRadioButton]] the error message is placed immediately after the component's [[WLabel]]; and
  * for all other WComponents which may be in an error state the error message is placed immediately after the form control.

  In the second and third cases the position of the error message will only be correct if the WComponent in an error state is enclosed in a suitable layout container. This is normally the case but issues may arise if, for example, a set of input components are placed in a single layout container (such as a single cell of a [[FlowLayout|WPanel FlowLayout]]) and separated only by white space. This situation is very unlikely to occur since it is normal practice to use the various layout tools to undertake structural layout and will never occur if [[WFieldLayout]] is used to create the layouts for form controls.

  ![A screenshot of a WValidationErrors in context error](img/WValidationErrors-inline.png)

## WValidationErrors error message

The automatic validation error message for a component in an invalid state is available for mandatory components which have not been completed. This error message uses the text content of the [[WLabel]] associated with the form input component and is of the form:

> Please enter [label text content]

If a custom error message is required, or if input validation other than simple completion is required (for example if a [[WNumberField]] must be within a certain range) then the error message must be explicitly specified for each such component.

**The error message must be a simple text string to meet [WCAG 2.0 guideline 3.3.1 (level A)](http://www.w3.org/TR/WCAG20/#minimize-error-identified)**.

## Indication of error state

For simple (labelable) [[form controls|WComponent form controls]] which may be in an error state (this excludes the labelable buttons) the indication of an error state is the presence of the in-context error message and the component itself is marked with the WAI-ARIA state "aria-invalid='true'".

WComponents which output a [[compound form control|WComponent form controls]], [[WFieldSet]], [[WMenu]] and [[WTable]] also have a red border placed around them with the in-content error message placed within that red border.

## Unusual error states

[[WMenu]], [[WFieldSet]] and [[WTable]] cannot themselves be in an error state, after all, they are not input controls. The support for placing these WComponents into an error state is to indicate that there is an error with some part of that control.

For [[WTable]] this error state may indicate that some part of particular rows or columns must be completed. For example a table column may include a group of [[WCheckBox]] components, one per row, where at least one [[WCheckBox]] must be checked. It would be incorrect to mark every [[WCheckBox]] as mandatory since that would mean that every [[WCheckBox]] must be checked and would result in an individual error message for each [[WCheckBox]]. A custom validation scenario can be created for this case and the validation error be associated with the [[WTable]].

With [[WFieldSet]] the case is a little more clear. A [[WFieldSet]] can be marked as mandatory which implies that at least one field within the [[WFieldSet]] must be completed. As with the [[WTable]] example above it would be incorrect to mark each field as mandatory. The custom validation scenario would mark the [[WFieldSet]] as being invalid. A typical example of this is a [[WFieldSet]] for ascertaining a telephone number and is described in more detail in the documentation for [[WFieldSet]].

[[WMenu]] does support selection of [[WMenuItem]] components within it. The error state of a [[WMenu]] would then be a case similar to that of [[WTable]] outlined above where a failure to select a required number of [[WMenuItem]]s would trigger a custom validation scenario.

If your design requires this type of validation then the validation scenario and custom error message(s) must be explicitly specified.

## Related Components

* [[WMessageBox]]
* [[WMessages]]

## Further information

* [WCAG 2.0 Guideline 3.3.1: error identification](http://www.w3.org/TR/WCAG20/#minimize-error-identified);
* [WCAG 2.0 technique G83: Providing text descriptions to identify required fields that were not completed](http://www.w3.org/TR/2012/NOTE-WCAG20-TECHS-20120103/G83);
* [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WValidationErrors.html);
* [SchemaDoc](https://bordertech.github.io/wcomponents/schema/validationErrors_xsd.html);
* [[List of WComponents]].
