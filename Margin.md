A number of layout components are able to have a margin applied to them to allow for more flexible layouts without having to resort to multiple nested [[WPanel]] with [[FlowLayout|WPanel FlowLayout]] or similar.

A margin may be set on any or all of the following sides of a the component:

* `NORTH` (top);
* `EAST` (right);
* `SOUTH` (bottom); or
* `WEST` (left).

Margins may be used to move blocks of content away from each other and would most often be used as one of `NORTH` or `SOUTH` in a set of vertically arranged components.

## Weaknesses of Margin

When a Margin is added to a WComponent the size of the margin is a fixed number of pixels. This is all fine and dandy for applications which run in a known, reasonably static environment such as on an intranet. It does, however, pose problems for those who require responsive design.

For this reason it may be more appropriate to specify common inter-block margins in a theme or by using application level CSS; see:

* [[WComponents HTML class property]];
* [[Adding custom CSS]]; and
* [[Creating a theme]].

This issue will be alleviated to a degree in WCompoennts 1.2.0.

## Components which are marginable

* [[WCollapsible]]
* [[WDefinitionList]]
* [[WFieldLayout]]
* [[WFieldSet]]
* [[WHeading]]
* [[WMenu]]
* [[WPanel]]
* [[WRow]]
* [[WSection]]
* [[WTable]]
* [[WTabSet]]
