WContainer is a particularly remarkable WComponent and one you may never actually consider using: but you should. WContainer is remarkable because it has absolutely no UI artifact or impact. It does not exist in the XML output by the WComponents Java and does not, therefore have a transform or any client side code.

## What is it?

WContainer is used to group other WComponents. These can then be manipulated as if they were a single component. So, for example, a group of WComponents may be placed in a single layout cell by placing them into a WContainer.

For UI purposes WContainer may be used to group components into a single unit for layout purposes.

## Why specify WContainer?

One may expect that WContainer will be used by developers for grouping without UI artifacts. WContainer, however, looks remarkably like a [[WPanel]] with no type when looking at a UI wireframe, since they both have no direct appearance in the UI. [[WPanel]] will always output at least two HMTL div element which will add weight to your UI and therefore reduce performance. WContainer does not do this.

If your application does not need to address a group of components as a group (for [[WAjaxControl]] or [[WSubordinateControl]] targetting for example) then you should specify WContainer to remove any possible ambiguity.

## When WContainer should not be used

WContainer should not be specified if the grouped components are already grouped in some other way, for example in a [[FlowLayout]], [[WFieldLayout]] or [[WFieldSet]]. If the group of components has a semantic meaning then WContainer is certainly inappropriate and [[WFieldSet]], [[WCollapsible]] or a [[WPanel]] of a particular type may be more appropriate.

WContainer has no UI artifact and therefore cannot be used as a target for [[WAjaxControl]] or [[WSubordinateControl]], therefore you should specify a [[WPanel]] with no type for a group which needs to be the target of one of these.

If you are grouping a set of radio buttons or check boxes you should consider [[WRadioButtonSelect]] or [[WCheckBoxSelect]].

For general layout you should consider a WPanel with a layout but groups within a cell of a layout may be suitable candidates for WContainer.

## Related WComponents
* [[WPanel]]
* [[FlowLayout]]
* [[ColumnLayout]]
* [[GridLayout]]
* [[BorderLayout]]
* [[ListLayout]]

## Further information
* [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WContainer.html);
* [[List of WComponents]].
