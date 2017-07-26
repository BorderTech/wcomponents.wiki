<!-- TOC depthFrom:2 depthTo:4 withLinks:1 updateOnSave:1 orderedList:0 -->

- [Spacing in the Java API](#spacing-in-the-java-api)
	- [Calculating gaps](#calculating-gaps)
- [Spacing in a WComponents theme](#spacing-in-a-wcomponents-theme)
	- [Theme development](#theme-development)

<!-- /TOC -->

Many WComponents create structures which create many HTML elements. Others are layout components which allow simple layouts to be created in Java.

In both of these cases there are rules for separating HTML elements or content components within the structure.

**NOTE:** This was updated to include [[Margin]] in WComponents 1.2.0

## Spacing in the Java API

Some components allow the space between content components to be specified within the application. This is normally done using properties `gap` (where only one of a vertical or horizontal space is appropriate), `hgap` (for horizontal spacing) and `vgap` (for vertical spacing).

In legacy layouts these were both integer properties which allowed any arbitrary spacing to be applied. This made construction of responsive UIs more difficult than was necessary and prevented the application of a consistent theme-wide appearance. This was modified in WComponents version 1.1.4 to enforce a small set of allowed gaps. The actual number and size of gaps was determined by each theme but method and defaults are described in [Calculating gaps](#calculating-gaps). This theme-based calculation has been moved to the Java API in 1.4.0.

The support for `gap`, `hgap` and `vgap` is as follows:

  - [[WList|WPanel ListLayout]] applies `gap` as `hgap` if its `type` property is `FLAT` otherwise `vgap`;
  - [[WPanel BorderLayout]] has support for both `hgap` and `vgap`;
  - [[WPanel ColumnLayout]] has support for both `hgap` and `vgap`;
  - [[WPanel FlowLayout]] applies `gap` as `vgap` if its `align` property is `VERTICAL` otherwise `hgap`;
  - [[WPanel ListLayout]] applies `gap` as `hgap` if its `type` property is `FLAT` otherwise `vgap`;
  - [[WRow]] support `gap` as `hgap`.

### Calculating gaps

The `gap`/`hgap`/`vgap` is be applied as follows:

1. If `hgap`/`vgap` is not set then there will be no horizontal space between components. This may be overridden within a theme but default spacing is usually better determined on a case-by-case basis.
2. An arbitrary but coherent theme-determined value of `hgap` is deemed to mean:
    - a small value (default  <= 4 being approx. 0.25rem) is a small gap;
    - a medium value (default <= 8 being approx. 0.5rem) is a medium gap; and
    - a large value  (default <= 16) is a large gap.
    - a very large value (default > 16) is an extra-large gap.
3. Each of the gap types is indicated as a class name on the parent element of the items to be spaced. In a [[ColumnLayout|WPanel ColumnLayout]], for example, `vgap` class names are applied to the ColumnLayout root as these apply to the rows in the layout whereas the hgap class is applied to the rows in the [[ColumnLayout|WPanel ColumnLayout]] as the `hgap` applies to the columns. This allows nested layouts without CSS selector cascade issues.
4. The CSS then uses these class names to set a coherent and consistent gap based on the applied design standards.

The class attribute values for `hgap` are (from small to large):

  - `wc-hgap-sm`
  - `wc-hgap-med`
  - `wc-hgap-lg`
  - `wc-hgap-xl`

The class attribute values for `vgap` are (from small to large):

  - `wc-vgap-sm`
  - `wc-vgap-med`
  - `wc-vgap-lg`
  - `wc-vgap-xl`

## Spacing in a WComponents theme

Some compound components which are not containers (for example [[WCheckBoxSelect]]) have spacing between components. This is an instrinsic part of the theme and should be created to meet the design standards for the applications being built using that theme. A typical example of this is the space between [[WField]]s within a [[WFieldLayout]]. It is **strongly recommended** that individual consuming applications **do not** change these spaces: they are there for a reason. Containers are usually [[Marginable|Margin]] so may have space put around them.

### Theme development

The spaces internal to the default theme are set in a set of Sass variables. The easiest and most consistent manner to change spaces is to change the value of one or more of these variables. It is a simple matter to add new variables for re-usable spaces. It is suggested one ought avoid specifying an explicit space size within a component's Sass but there is nothing to stop one doing this.

## Further information

- [[Margin]]
- [[Size]]
