- [Invisible labels](#invisible-labels)
    - [Form control components](#form-control-components)
    - [WFieldSet](#wfieldset)
- [Unlabelled controls](#unlabelled-controls)
- [Further information](#further-information)


Any component which creates a [[labellable element|WComponent form controls#wcomponents-which-output-labelable-elements]] (except buttons or those in a read-only state) or a fieldset (including [[WFieldSet]] and [[complex form controls|WComponent form controls#wcomponents-which-output-complex-form-controls]]) **must** have an accessible label **of some form**.

This label is usually in the form of a [[WLabel]] (or [[WDecoratedLabel]] for [[WFieldSet]]). If the label should not appear in the UI then it may be removed from the view but still remain accessible.

## Invisible labels

Sometimes a UI design has form controls which do not have obvious, clearly visible labels. This requires that the purpose of the form control be obvious from context. It could, for example, be appropriate in a multi-line address box to have a second address line text input which does not have a visible label.

There are methods to ensure an application has accessible WCAG 2.0 compliant form controls even when visible labels are not wanted.

### Form control components

A [[form control component|WComponent form controls]] _should_ be labelled with a [[WLabel]]. If the [[WLabel]] is not to appear in the UI then it can be moved out of view using its [[hidden property|WLabel#hiding]] using `setHidden(true)`.

There are alternatives for [[WComponent form controls]] when the UI should not show a visible label and using [[WLabel]] is inefficient or impossible:

- set the component's [[toolTip property|WComponents toolTip property]] (see [WCAG 2.0 H65][H65]); or
- set the component's [[accessibleText property|WComponents accessibleText property]] (See [the aria-label attribute][aria-label]).

If either of these options are used then the relevant property should, of course, be set to a reasonable value. Both of these are controversial and it is almost always better to use a [[WLabel]], even if that [[WLabel]] is then moved out of the view.

### WFieldSet

If a [[WFieldSet]] should appear without its legend then the [[WFieldSet appearance|WFieldSet#configuring-appearance]] should be used using either `setFrameType(WFieldSet.FrameType.NO_TEXT)` or `setFrameType(WFieldSet.FrameType.NONE)`.

It is rather difficult to justify a fieldset without a visible legend but it _could_ be appropriate if:
- the [[WFieldSet]] is added to a [[WFieldLayout]] as the component part of [[addField|WFieldLayout#adding-fields]] **and**
- the [[WFieldLayout]] has [[Layout.FLAT|WFieldLayout#layouts]] **and**
- there is a [[WLabel]] or String label (not `null`) as part of the [[WField]].

## Unlabelled controls

If any [[WComponent form controls]] (not in a read-only state) or [[WFieldSet]]s are not appropriately labelled then a **warning** label _may_ appear in the UI. This will be of the form "This component requires a label" as shown in the illustration below.

![Unlabelled WTextField with warning label](img/unlabelled-wtextfield.png)

This warning label is a valid HTML label element if the Unlabelled component outputs a [[labellable element|WComponent form controls#wcomponents-which-output-labelable-elements]] and forms part of the legend if the component is a [[WFieldSet]] or [[complex form control|WComponent form controls#wcomponents-which-output-complex-form-controls]].

This warning will be generated if:

- the label/legend is absent _or_ if it is present but has no palpable text content _and_ does not contain an image with a non-empty `alt` attribute; **and**
- the component's [[toolTip property|WComponents toolTip property]] (where available) is absent or set to an empty string; **and**
- the component's [[accessibleText property|WComponents accessibleText property]] (where available) is absent or set to an empty string.

The label/legend containing the warning will be forced to be on-screen even of the settings of the [[WLabel]] or labelled component are such that the label/legend _should_ be out of the viewport.

**There are no exceptions to this**. There are several ways to make (moderately and more-or-less-acceptably) accessible UIs without visible labels as [described above](#invisible-labels). Having a form control with no palpable label (or equivalent) is simply unacceptable

## Further information

- [[Accessibility]];
- [WCAG H65: Using the title attribute to identify form controls when the label element cannot be used][H65]
- [[WLabel]];
- [[WComponents toolTip property]];
- [[WComponents accessibleText property]];
- [[List of WComponents]].

[H65]: https://www.w3.org/TR/WCAG20-TECHS/H65.html
[aria-label]: https://www.w3.org/TR/wai-aria/#aria-label
