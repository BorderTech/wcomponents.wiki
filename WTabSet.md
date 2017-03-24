WTabSet is a component used to create tabbed or accordion interfaces. Each tab is created from a [[WTab]].

## Contents

<!-- TOC depthFrom:2 depthTo:3 withLinks:1 updateOnSave:0 orderedList:0 -->

- [Contents](#contents)
- [Why use WTabSet](#why-use-wtabset)
	- [UI components](#ui-components)
	- [Suggested uses](#suggested-uses)
	- [When not to used](#when-not-to-used)
- [Accessibility](#accessibility)
- [Usability](#usability)
	- [Mandatory Fields](#mandatory-fields)
	- [Dependent processes](#dependent-processes)
- [Creating a WTabSet](#creating-a-wtabset)
- [HTML output](#html-output)
- [UI Properties](#ui-properties)
	- [The TabSetType property](#the-tabsettype-property)
	- [The contentHeight property](#the-contentheight-property)
	- [The disabled property](#the-disabled-property)
	- [The single property](#the-single-property)
- [Responsive design](#responsive-design)
- [Related Components](#related-components)
- [Further information](#further-information)

<!-- /TOC -->

## Why use WTabSet

The one true answer to this is "don't". However, if an application has a need for a tabbed or accordion interface then WTabSet will do that and do it in a manner compatible with WCAG 2.0 guidelines.

WTabSet can be used to create:

  - a regular tabset with the tabs across the top of the content;
  - a regular tabset with tabs to the left of the content;
  - a regular tabset with tabs to the right of the content (though this is **not recommended**); or
  - an accordion where the tabs and content are interleaved.

### UI components

WTabSet can create two separate but related UI components as determined by the type property:

  - A tab set

  ![An example tabset](img/WTabSet-top.png)

  - An accordion
  ![An example accordion](img/WTabSet-accordion.png)

The main differences between these are:

  - A tab set has a group of openers (the tabs) and a single panel in which the content of the 'open' tab is displayed; whereas an accordion has the openers and content interleaved.
  - A tab set must have exactly one tab 'open' whereas an accordion may have 0...`n` of `n` tabs open.
  - As a corollary to the above in a tab set opening a closed tab will always close the currently open tab and a tab may only be closed by opening another tab in the same tab set; whereas in an accordion opening and closing tabs is independent of all other tabs in the accordion (unless the [single property](#the-single-property) is `true`) and an open tab may be closed directly.
  - The interaction models for the two components differ in important areas and if you intend to design a UI which uses a WTabSet then you should be familiar with the WAI-ARIA authoring practices for each:
    - [WAI-ARIA Authoring Practices for tab sets](http://www.w3.org/TR/wai-aria-practices/#tabpanel);
    - [WAI-ARIA Authoring Practices for accordions](http://www.w3.org/TR/wai-aria-practices/#accordion);

### Suggested uses

WTabSet is not as good a UI tool as some seem to think but it is not totally worthless. If you are reading this on GitHub take a look up the top of this page: the GitHub UI is based on a tab set. This is because each segment of the UI is an independent process and a user is only expected to interact with one at a time.

A process may be a candidate for a WTabSet if:

  - the user can choose to interact with the contents of _every_ [[tab|WTab]] in the WTabSet in _any_ order; **and**
  - interacting with one [[tab|WTab]] has **no impact** on the use of any other [[tab|WTab]]; **and**
  - the non-use of any [[tab|WTab]] does not cause a block in the flow of use of the processes in any other [[tab|WTab]].

### When not to used

If an application flow causes **any** cross-dependencies between the process of interacting with **any** [[tab|WTab]] in **any** order then it is **not** a good candidate for a WTabSet.

If a requirement of moving through a process involves disabling other [tabs|WTab]] or their [[content|WTab#the-tab-content]] as a consequence of interacting with controls in the current [[tab|WTab]] then the process does not lend itself to a tabbed interface and WTabSet should not be used.

## Accessibility

The underlying structure of a tab set and an accordion has been carefully determined to provide a component which meets WCAG 2.0 AAA accessibility requirements if used unmodified. The styling of the components and the interaction controllers then use the accessibility features as the determinant of appearance and function.

It is still possible to build an inaccessible tab set by specifying non-palpable or inaccessible content as the sole content of a [[tab's|WTab]] [[label|WDecoratedLabel]].

When the WTabSet outputs a tab set the [[tab openers|WTab]] are grouped into an element with a [WAI-ARIA role of tablist](http://www.w3.org/TR/wai-aria/roles#tablist). The tab content is output into a container with a [WAI-ARIA role of tabpanel](http://www.w3.org/TR/wai-aria/roles#tabpanel).

Keyboard navigation between [[tab openers|WTab]] in a WTabSet is outlined in [[this section of the WTab documentation|WTab#keyboard-control]].

## Usability

A WTabSet allows content to be hidden from the user. If this content includes data input controls then it is possible that those controls will not be seen.

### Mandatory Fields

A user interface should **never** have mandatory fields in a tab which is closed when the page loads. This means that you should not design an interface that has mandatory fields on more than one tab of a tab set and preferably not design a tab set with mandatory fields on any tab.

In modern user agents a failure to complete a mandatory field may block form submission with a user-agent generated error message. If the mandatory field is in a closed tab then the user-agent generated message will not be visible to the user and the submission will appear to have silently failed for no reason.

### Dependent processes

A user interface should not use [[tabs|WTab]] to split up a set of dependent processes, i.e. any set of interactions in which the data, flow or controls of one are dependent on the state of another. [[Tabs|WTab]] may be accessed by the user in any order so are not an appropriate mechanism to control flow through a set of steps. Progressively enabling [[tabs|WTab]] is rather silly.

## Creating a WTabSet

WTabSet has two simple constructors. It should be noted though that the [`TabSetType`](#the-tabsettype-property) may only be set in the constructor.

``` java
// a default tabset (tabs on top)
WTabSet tabset = new WTabSet();
// tabs to the left of the content
WTabSet tabsetLeft = new WTabSet(TabSetType.LEFT);
// an accordion
WTabSet accordion = new WTabSet(TabSetType.ACCORDION);
```

## HTML output

The wrapper element of a WTabSet if a [HTML div element](https://html.spec.whatwg.org/multipage/semantics.html#the-div-element). WTabSet **must not** be placed in any container WComponent which may only [[contain phrasing content|WComponent content models#components-which-require-phrasing-content]].

## UI Properties

The following are the properties of WTabSet which are available for manipulation within an application and which have a UI consequence.

### The TabSetType property

This property determines the UI widget (tab set or accordion) and the positioning of the tabs in a tab set. Available settings are:

  - TOP (default) which produces a tab set and places the tabs above the content

  ![example TabSetType.TOP](img/WTabSet-top.png)

  - LEFT which produces a tab set and places the tabs to the left of the content

  ![example TabSetType.LEFT](img/WTabSet-left.png)
  - RIGHT which produces a tab set and places the tabs to the right of the content

  ![example TabSetType.RIGHT](img/WTabSet-right.png)
  - ACCORDION which produces an accordion

  ![example TabSetType.ACCORDION](img/WTabSet-accordion.png)

The property is set only in a constructor so to set a type other than TabSetType.TOP one would use the constructor with the TabSetType argument:

``` java
// tabs to the left of the content
WTabSet tabset = new WTabSet(TabSetType.LEFT);
// an accordion
WTabSet accordion = new WTabSet(TabSetType.ACCORDION);
```

### The contentHeight property

This property may be used to set a fixed height for the content panel(s) of the WTabSet. If the content of the tab exceeds the set height the tab will be internally scrollable. It is a String property and it is incumbent on the developer to ensure the value set has a meaning in CSS.

  ![example with contentHeight set](img/WTabSet-contentheight.png)

``` java
WTabSet tabset = new WTabSet(TabSetType.LEFT);
// this will fix the height of tabs:
tabset.setContentHeight("15em");
// this will cause nothing but merriment to those
// looking at your application source
tabset.setContentHeight("really_big");
```

### The disabled property

A WTabSet may be disabled on page load. When disabled the WTabSet will not respond to user input or interaction. No [[WTab]] in the WTabSet will respond to user interaction. Form controls in the content of open tab(s) are not automatically disabled by disabling the WTabSet.

This property may be used in conjunction with [[WSubordinateControl]] controls to enable or disable content without making another server call. Individual [[WTab]]s may also be disabled and it is hard to make an argument for disabling a complete WTabSet. This property is, therefore, under review.

### The single property

This is a boolean property which applies only to accordions. When set the accordion will only open one tab at a time.

## Responsive design

The arrangement of [[tabs|WTab]] in a tabset may result in sub-optimal rendering on small screens if the WTabSet [type](#the-type-property) is not `ACCORDION`. To overcome this the following responsive design aspects are built in to WComponents but may be overridden using [application level CSS|Adding custom CSS]].

  - When the viewport width is 1000px or below [types](#the-type-property) `LEFT` and `RIGHT` are renders with the tabs on top of the content as per [type](#the-type-property) `TOP`.
  - When the viewport width is 773px or below then **all** [types](#the-type-property) are rendered as accordions. WTabSets which are not of [type](#the-type-property) `ACCORDION` are restored to their former [type](#the-type-property) if the viewport width subsequently returns to greater than 773px.

More information, including information regarding customising responsive design, can be found in [[Responsive design]].

## Related Components

  - [[WTab]]
  - [[WPanel]]
  - [[WCollapsible]]

## Further information

  - [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WTabSet.html);
  - [WAI-ARIA role of tablist](http://www.w3.org/TR/wai-aria/roles#tablist);
  - [WAI-ARIA role of tabpanel](http://www.w3.org/TR/wai-aria/roles#tabpanel);
  - [WAI-ARIA Authoring Practices for tab sets](http://www.w3.org/TR/wai-aria-practices/#tabpanel);
  - [WAI-ARIA Authoring Practices for accordions](http://www.w3.org/TR/wai-aria-practices/#accordion);
  - [[Responsive design]];
  - [[List of WComponents]].
