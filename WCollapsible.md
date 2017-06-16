WCollapsible is a component for adding a section of content which is able to be collapsed down to a label.

<!-- TOC depthFrom:2 depthTo:3 withLinks:1 updateOnSave:0 orderedList:0 -->

- [Why use WCollapsible](#why-use-wcollapsible)
- [Creating a WCollapsible](#creating-a-wcollapsible)
- [Accessibility](#accessibility)
  - [Keyboard control](#keyboard-control)
  - [Using a heading as the label element](#using-a-heading-as-the-label-element)
- [Usability](#usability)
- [Appearance](#appearance)
  - [Appearance of heading level](#appearance-of-heading-level)
- [HTML output](#html-output)
  - [Labelling element restrictions](#labelling-element-restrictions)
- [UI-related Properties](#ui-related-properties)
  - [The open property](#the-open-property)
  - [The hidden property](#the-hidden-property)
  - [The mode property](#the-mode-property)
- [Grouping WCollapsibles](#grouping-wcollapsibles)
  - [Grouped behaviour for nested WCollapsibles](#grouped-behaviour-for-nested-wcollapsibles)
- [Naming contexts](#naming-contexts)
- [Related components](#related-components)
- [Further information](#further-information)

<!-- /TOC -->

## Why use WCollapsible

WCollapsible allows a chunk of optional UI to be moved out of the way. Whether this is a good thing is a matter of debate. Some possible uses of WCollapsible include:

- hiding optional search criteria if the common use-case is for a simple search but there is a need for possible refinements;
- hiding filter criteria or initial search criteria when showing a result set so that t he user can refer back to and potentially refine a search without having the search controls clutter the results view;
- putting too much stuff into a single page.

Using several WCollapsible components to simply place a whole lot of application information or controls into a single view is not uncommon but is not a good design paradigm. Using [[LAZY ajax mode|Ajax modes]] can help improve performance in cases where much of the UI is unnecessary for most common uses.

If a UI design calls for a number of consecutive WCollapsible controls in a view it _may_ be more appropriate to use an [[accordion tabset|WTabSet]].

## Creating a WCollapsible

A WCollapsible must have a content component when being instantiated. It is **highly** recommended that this component be a [[WContainer]] unless specific layout is required within the WCollapsible's content. In this latter case it _may_ be approporiate to use a [[WPanel]]. If a [[WPanel]] is used as the WCollapsible's content container it is **highly recommended** that the [[WPanel]] not have its type set.

A WCollapsible also requires a heading. This can be a String or a [[WDecoratedLabel]]. If the WCollapsible has a String heading this is converted to a [[WDecoratedLabel]] with the String content forming the `body` segment. In both cases the [[WDecoratedLabel]] may be obtained for further manipulation.

``` java
// container may be added to later.
WContainer collapsibleContent = new WContainer();
// assume a string label for now
WCollapsible collapsible = new WCollapsible(collapsibleContent, "Further details");
```

The WCollapsible may also be created with a specified [[Mode|Ajax modes]].

``` java
// container may be added to later.
WContainer collapsibleContent = new WContainer();
// lazy mode is useful if we expect the probability the collapsible will be opened is low.
WCollapsible collapsible = new WCollapsible(collapsibleContent, "Further details",
    CollapsibleMode.LAZY);
```

If the view contains a [[CollapsibleGroup]] then the WCollapsible may be added to it during construction.
``` java
CollapsibleGroup group = new CollapsibleGroup();
// probably want to attach a WCollapsibleToggle to the group at some stage.

//...

// container may be added to later.
WContainer collapsibleContent = new WContainer();
// lazy mode is useful if we expect the probability the collapsible
// will be opened is low.
WCollapsible collapsible = new WCollapsible(collapsibleContent,
    "Further details", CollapsibleMode.LAZY, group);
```

## Accessibility

### Keyboard control

The open state of a WCollapsible may be toggled from the keyboard using the SPACE bar. If the user agent has no native support for details/summary then the summary element has a role of `button` and the open state of the details element is reflected in the `aria-expanded` attribute.

The summary content may be exposed as a heading using the [`headingLevel` property](#using-a-heading-as-the-label-element) which may help some user agents and assistive technologies provide landmarks and navigation cues for complex interfaces.

The summary is generated from WDecoratedLabel so _could_ contain complex content. This should be avoided and the summary content must comply with the content model of the [summary element](https://html.spec.whatwg.org/multipage/forms.html#the-summary-element). More importantly: the summary should stand as a brief and meaningful summation of the WCollapsible's content.

### Using a heading as the label element

The [[HeadingLevel]] property allows the WCollapsible's labelling component to be exposed as a [HTML heading element h1-h6](https://html.spec.whatwg.org/multipage/sections.html#the-h1,-h2,-h3,-h4,-h5,-and-h6-elements). This can improve accessibility for views which contain many WCollapsibles with repeated content. This scenario _could_ be considered a design flaw. This property must be used with caution though as it can lead to the creation of other accessibility problems.

If the headingLevel is set then the appropriate [[HeadingLevel]] must be used. A WCollapsible does not create a sectioning root. Therefore the [[HeadingLevel]] should almost certainly **not** be `HeadingLevel.H1`. The heading **must** be sequential within the nearest ancestor sectioning root. See [[specifying the HeadingLevel|HeadingLevel#specifying-the-headinglevel]] for more information.

``` java
// given a WCollapsible collapsible
// set it's label content to be in a H2 element.
collapsible.setHeadingLevel(HeadingLevel.H2);
```

**Note** that the [[labelling component|WDecoratedLabel]] of a WCollapsible will remain a [HTML summary element](https://html.spec.whatwg.org/multipage/forms.html#the-summary-element). If the [[heading level|HeadingLevel]] is set then the content of the labelling component must comply with the content requirements and restrictions of both the [summary element](https://html.spec.whatwg.org/multipage/forms.html#the-summary-element) and a [heading element](https://html.spec.whatwg.org/multipage/semantics.html#the-h1,-h2,-h3,-h4,-h5,-and-h6-elements).

##  Usability

You should refrain from putting _mandatory_ form controls into the content of a WCollapsible which is not open by default. All input controls _should_ be perceivable by the user. If a section of a UI is optional then it _may_ be a candidate to inclusion in a WCollapsible but it also _may_ be a candidate for removal.

A view which has several or nested WCollapsibles may be too complex and be a candidate for redesign. Any view which contains nested WCollapsibles or more than approximately 3-5 WCollapsibles should undergo further user testing.

## Appearance

The default appearance of a WCollapsible is very simple to allow for themeing.
![A screenshot of WCollapsibles](img/WCollapsible.png)

### Appearance of heading level

The default theme styles all heading levels so that they appear exactly as a WCollapsible with no heading level set. This is done to ensure consistent UIs and to make theme overrides easier. The setting of a heading level is generally done to aid users of some assistive technologies by providing landmarks within a complex UI. As mentioned previously: this scenario _could_ be considered a design flaw. The first illustration below shows a WCollapsible with heading level set to `HeadingLevel.H2`, the second is a closed WCollapsible with no heading level as a comparison.

![A screenshot of WCollapsible which is closed and has heading level H2](img/WCollapsible_h2.png)
![A screenshot of WCollapsible which is closed](img/WCollapsible_closed.png)

## HTML output

WCollapsible outputs a [HTML details element](https://html.spec.whatwg.org/multipage/forms.html#the-details-element). The WCollapsible's labelling element outputs a [HTML summary element](https://html.spec.whatwg.org/multipage/forms.html#the-summary-element).

Any WComponent may be added to the content of a WCollapsible.

### Labelling element restrictions

The WCollapsible's labelling element must comply with the following requirements:

  - the content must provide an adequate short summary of or caption for the WCollapsible's content;
  - the content must include palpable content;
  - the content must include content which is available to assistive technologies, for example if the labelling element contains only an image then that image must have an appropriate 'alt' attribute which indicates the intent and purpose of the WCollapsible's labelling element and content;
  - the content must contain only phrasing content;
  - the content must be suitable for a [HTML summary element](https://html.spec.whatwg.org/multipage/forms.html#the-summary-element).

It is recommended that the [[labelling element|WDecoratedLabel]] should not contain any [[interactive content|WComponent content models#interactive-components]] as this may lead to usability problems when the interactions with the [[labelling element|WDecoratedLabel]] which is also the controller for the open state of the WCollapsible may conflict with or be perturbed by the interactions for the added interactive content.

## UI-related Properties

### The open property

This property indicates whether a WCollapsible is 'open' on page load. The default is to be closed/collapsed (i.e. not open). The open state of any WCollapsible has no impact on the open state of other WCollapsibles in the UI.

When specifying a WCollapsible you must indicate the conditions under which it should be open on page load.

This property, whilst exposed as `@open` is set in reverse using the set/isCollapsed accessors.

``` java
// given a WComponent collapsibleContent,
// a WDecoratedLabel or String label
WCollapsible collapsible = new WCollapsible(collapsibleContent, label);
// to set the WCollapsible to be open on first use:
collapsible.setCollapsed(false);
```

To determine the open state of a WCollapsible:
``` java
// given a WCollapsible collapsible
collapsible.isCollapsed()
    ? /* do something if not open */
  : /* do something if open */;
```

#### Screenshots

![A screenshot of WCollapsible which is closed](img/WCollapsible_closed.png)

![A screenshot of WCollapsible which is open](img/WCollapsible_open.png)

### The hidden property

A WCollapsible may be hidden on page load. When hidden the WCollapsible is not available to any compliant user agent. It is present in the source and is not obscured in any way. This property is determined by a [[WSubordinateControl]]. When a WCollapsible is hidden all of its content is hidden.



### The mode property

WCollapsible has a `mode` property which indicates how the WCollapsible's content is loaded, including [[Ajax modes]]. This is important in ensuring optimal performance of your applications and the mode should be explicitly specified for every WCollapsible. All modes outlined in [[Ajax modes]] are available to WCollapsible.

## Grouping WCollapsibles

WCollapsibles may be grouped so that they can be controlled by a [[WCollapsibleToggle]]. This is done by adding each WCollapsible to a [[CollapsibleGroup]]. The important part of this for UI analysts and designers is that if a [[WCollapsibleToggle]] is included in your UI you must indicate every WCollapsible included in the group. For more information see [[CollapsibleGroup]].

A WCollapsible may be grouped by:

  - adding the CollapsibleGroup during construction;
  ``` java
// given a WComponent collapsibleContent,
// a WDecoratedLabel or String label
// a CollapsibleMode mode
// and a CollapsibleGroup group
WCollapsible collapsible = new WCollapsible(collapsibleContent,
    label, mode, group);
  ```
  - Setting the CollapsibleGroup on the WCollapsible;
  ``` java
// given a WComponent collapsibleContent,
// a WDecoratedLabel or String label
WCollapsible collapsible = new WCollapsible(collapsibleContent, label);
// assuming a CollapsibleGroup group
collapsible.setGroup(group);
  ```
  or
  - Adding the WCollapsible to a CollapsibleGroup.
  ``` java
// given a WComponent collapsibleContent,
// a WDecoratedLabel or String label
WCollapsible collapsible = new WCollapsible(collapsibleContent, label);
//...
// assuming a CollapsibleGroup group
group.addCollapsible(collapsible);
  ```

### Grouped behaviour for nested WCollapsibles

A WCollapsibleToggle will only act on WCollapsibles explicitly added to its group. If a WCollapsible in a [[CollapsibleGroup]] has WCollapsibles in its content they will not be affected by the [[WCollapsibleToggle]] unless they are also in the same group.

## Naming contexts

WCollapsible may be used to create a [[naming context|WNamingContext#using-naming-contexts]] rather than using a separate [[WNamingContext]].

## Related components

  - [[WPanel]]
  - [[WSection]]
  - [[WCollapsibleToggle]]
  - [[CollapsibleGroup]]
  - [[WTabSet]] which can be rendered as an `ACCORDION` which has intrinsic "groupiness".

## Further information

  - [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WCollapsible.html);
  - [HTML Specification](https://html.spec.whatwg.org/multipage/forms.html#the-details-element);
  - [[List of WComponents]].
