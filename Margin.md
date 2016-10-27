Margin is used to set space around a container component. It is usually better to do this in [[application specific CSS|Adding custom CSS]].

<!-- TOC depthFrom:2 depthTo:4 withLinks:1 updateOnSave:0 orderedList:0 -->

- [Introduction](#introduction)
- [Why use Margin](#why-use-margin)
- [Adding margin](#adding-margin)
- [Implementing Margin](#implementing-margin)
	- [Margin sizes](#margin-sizes)
- [Marginable WComponents](#marginable-wcomponents)
- [Using margin classes in templates](#using-margin-classes-in-templates)
- [Theme developers](#theme-developers)
	- [Templates](#templates)
- [Related topics](#related-topics)
- [Further information](#further-information)

<!-- /TOC -->

## Introduction

A number of layout [components](#marginable-wcomponents) are able to have a margin applied to them to allow for more flexible layouts without having to resort to multiple nested [[WPanel]]s with [[FlowLayout|WPanel FlowLayout]] or similar.

**NOTE**: for historical reasons Margins are set as integers but are then manipulated in the client code to emit a limited set of margin sizes as HTML class attribute values. This was done to enforce consistency and allow easier responsive design. In WComponents 2.0 Margins will be instantiated using a size enum or similar to bring the Java API and UI back into a consistent state.

A margin may be set on any or all of the following sides of a the component:

  - `NORTH` (top);
  - `EAST` (right);
  - `SOUTH` (bottom); or
  - `WEST` (left).

Margins may be used to move blocks of content away from each other and would most often be used as one of `NORTH` or `SOUTH` in a set of vertically arranged components.

## Why use Margin

Margin can be used to put space between sibling components in the same container and are, in most circumstances, preferable than using a `VERTICAL` [[WPanel FlowLayout]] to apply space between a set of blocks.

It is difficult to justify the existence of Margin in that it is another of those features which exists so that a Java web application does not have to use web technologies, which is a bit of a stretch and **very** hard to justify.

Margin does exist however and it does allow a pure Java mechanism to apply space around [some WComponents](#marginable-wcomponents).

## Adding margin

Margin has two constructors. One takes a single (non-negative) `int` argument and this margin is set on all sides of the [Marginable component](#marginable-wcomponents); the other takes four (non-negative) `int` arguments which are then applied to a side of the component. This is to allow more consistent and easier enforcement of standard styles. The `int` argument is a relic and is in the process of being phased out in favour of a size enumeration.

``` java
// a Margin of `8` on all sides of a component:
Margin symmetricMargin = new Margin(8);

// a Margin which is applied only to the top and bottom of
// a component: 8 at the top and 16 at the bottom:
Margin topBottomMargin = new Margin(8, 0, 16, 0);

// a margin which _could_ be different on each side of a component
Margin weirdMargin = new Margin(4, 12, 8, 30);
```

[Marginable components](#marginable-wcomponents) all have accessors for a Margin so:

``` java
marginable.setMargin(margin);

// or an inline instantiation:
anotherMarginable.setMargin(new Margin(8));
```

## Implementing Margin

Margins are specified as one or four integers but are applied as one of a set of margin classes. The integer margins are a relic of a very early framework and exist for backwards compatibility. The implementation of Margin using a set of classes is done to help implement a consistent UI design standard. It is expected that integer Margins will be phased out in WComponents  2.0.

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

  - `sm` for a small margin;
  - `med` for a medium margin;
  - `lg` for a large margin; and
  - `xl` for a very large margin.

The actual cut-off points and sizes of these margins are theme dependent. In the default theme the cut offs are as shown in the table below remembering that a margin of zero pixels is no margin. Some themes may apply in-built [[Responsive design]] to reduce the actual size of margin represented by each class when the UI is viewed on a small screen.

|suffix|Margin     int|margin size applied|
|------|--------------|-------------------|
|`sm`  | <= 4         | 0.25rem           |
|`med` | <= 8         | 0.5rem            |
|`lg`  | <= 16        | 1rem              |
|`xl`  | > 16         | 1.5rem            |

It may be more appropriate to specify common inter-block margins in a theme or by using application level CSS; see:

  - [[WComponents HTML class property]];
  - [[Adding custom CSS]]; and
  - [[Creating a theme]].

## Marginable WComponents

The full, up-do-date list should be in the [Marginable JavaDoc](http://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/Marginable.html). The following are the most common Marginable WComponents:

  - [[WCollapsible]]
  - [[WDefinitionList]]
  - [[WFieldLayout]]
  - [[WFieldSet]]
  - [[WHeading]]
  - [[WMenu]]
  - [[WPanel]]
  - [[WRow]]
  - [[WSection]]
  - [[WTable]]
  - [[WTabSet]]

## Using margin classes in templates

The classes used to set margins around a HTML element, as described [above](#margin-sizes), may be applied to elements used in templates. This allows construction of consistent template layouts which will fit well with WComponents added to them.

``` html
<div class="wc-margin-all-xl">
  This div has a really big margin all around it.
</div>
```

## Theme developers

The Sass used to generate the margin classes and sizes are controlled by a set of variables (all of which may be overridden). The Sass itself can be found in `wc.common.hvgap.scss`.

| Variable                    | Purpose
|-----------------------------|-----------------------------------------------------------------------------------
| `$wc-gap-suffix-list`       | This list provides **all** of the class suffixes which will be built into the CSS.
| `$wc-gap-small`             | The size of a small gap between elements, used for many gaps including small margins.
| `$wc-gap-normal`            | The size of a regular gap between elements, used for many gaps including medium margins.
| `$wc-gap-large`             | The size of a large gap between elements, used for many gaps including large margins.
| `$wc-gap-xl`                | The size of a very large gap between elements, used for many gaps including extra-large margins.
| `$wc-gap-reduce-when-narrow`| Allow margin, `hgap`and `vgap` gaps to shrink when viewed on a small screen. Set -1 to disable.
| `$wc-phone-gap-small`       | Size of a small gap on a small screen (unless `$wc-gap-reduce-when-narrow == -1`).
| `$wc-phone-gap-normal`      | Size of a regular gap on a small screen (unless `$wc-gap-reduce-when-narrow == -1`).
| `$wc-phone-gap-large`       | Size of a large gap on a small screen (unless `$wc-gap-reduce-when-narrow == -1`).
| `$wc-phone-gap-xl`          | Size of a very large gap on a small screen (unless `$wc-gap-reduce-when-narrow == -1`).

### Templates

If the list values in variable `$wc-gap-suffix-list` are changed then the template used to generate the margin classes must also be changed. In WComponents 1.x this is an XSLT file. The two need to be kept in sync for any of this to work.

## Related topics

  - [[Theme intra component spacing]]
  - [[Adding custom CSS]]
  - [[WComponents HTML class property]]

## Further information

  - [JavaDoc](http://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/Marginable.html)
  - [[List of WComponents]]
