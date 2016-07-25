<!-- TOC depthFrom:2 depthTo:4 withLinks:1 updateOnSave:0 orderedList:0 -->

- [Introduction](#introduction)
- [Implementing Margin](#implementing-margin)
	- [Margin sizes](#margin-sizes)
- [Components which are marginable](#components-which-are-marginable)
- [Related topics](#related-topics)

<!-- /TOC -->
## Introduction
A number of layout components are able to have a margin applied to them to allow for more flexible layouts without having to resort to multiple nested [[WPanel]] with [[FlowLayout|WPanel FlowLayout]] or similar.

A margin may be set on any or all of the following sides of a the component:

* `NORTH` (top);
* `EAST` (right);
* `SOUTH` (bottom); or
* `WEST` (left).

Margins may be used to move blocks of content away from each other and would most often be used as one of `NORTH` or `SOUTH` in a set of vertically arranged components.

## Implementing Margin

Margins are specified as one or four integers but are applied as one of a set of margin classes. The integer margins are a relic of a very early framework and exist for backwards compatibility. The implementation of Margin using a set of classes is done to help implement a consistent UI design standard.

### Margin sizes
If a Margin is applied to a WComponent it is exposed as a class value with the prefix as listed in the table below and a suffix determined by the margin size.

|Margin type |class prefix    |
|------------|----------------|
|`all`       |`wc-margin-all-`|
|`north`     |`wc-margin-n-`  |
|`east`      |`wc-margin-e-`  |
|`south`     |`wc-margin-s-`  |
|`west`      |`wc-margin-w-`  |

The suffix is one of four values where an integer value for margin is converted to a class in order to enforce UI consistency and design standards. This uses the same size determination as `vgap` and `hgap` as outlined in [[Theme intra component spacing]].

* `sm` for a small margin;
* `med` for a medium margin;
* `lg` for a large margin; and
* `xl` for a very large margin.

The actual cut-off points and sizes of these margins are theme dependent. In the default theme the cut offs are as shown in the table below remembering that a margin of zero pixels is no margin.

|suffix|[[Margin]] int|margin size applied|
|------|--------------|-------------------|
|`sm`  | <= 4         | 0.25rem           |
|`med` | <= 8         | 0.5rem            |
|`lg`  | <= 16        | 1rem              |
|`xl`  | > 16         | 1.5rem            |

It may be more appropriate to specify common inter-block margins in a theme or by using application level CSS; see:

* [[WComponents HTML class property]];
* [[Adding custom CSS]]; and
* [[Creating a theme]].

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

## Related topics
* [[Theme intra component spacing]]
* [[Adding custom CSS]]
* [[WComponents HTML class property]]
* [[List of WComponents]]
