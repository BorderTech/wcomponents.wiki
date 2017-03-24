WTab is a component for creating a single tab within a [[WTabSet]]. For each WTab a tab opener control will be created along with a panel for the tab's content.

## Contents

<!-- TOC depthFrom:2 depthTo:4 withLinks:1 updateOnSave:0 orderedList:0 -->

- [Contents](#contents)
- [Sample appearance](#sample-appearance)
- [Using WTab](#using-wtab)
- [Accessibility](#accessibility)
	- [Keyboard control](#keyboard-control)
- [Usability](#usability)
- [HTML output](#html-output)
	- [The tab opener](#the-tab-opener)
	- [The tab content](#the-tab-content)
- [UI Properties](#ui-properties)
	- [The hidden property](#the-hidden-property)
	- [The disabled property](#the-disabled-property)
	- [The open property](#the-open-property)
- [Modes and performance](#modes-and-performance)
- [Future developments](#future-developments)
- [Related Components](#related-components)
- [Further information](#further-information)

<!-- /TOC -->

## Sample appearance

  - A regular [[WTabSet]] containing several WTabs

  ![A tab set with several tabs](img/WTabSet-top.png)

  - An ACCORDION [[WTabSet]] containing several WTabs

  ![An accordion with several tabs](img/WTabSet-accordion.png)

## Using WTab

WTab is **only** used within a [[WTabSet]].

## Accessibility

Each tab opener has a [WAI-ARIA role of tab](http://www.w3.org/TR/wai-aria/roles#tab) and all of these for a given [[WTabSet]] are output into a container with the [WAI-ARIA role of tablist](http://www.w3.org/TR/wai-aria/roles#tablist)). The tab content is output into a container with a [WAI-ARIA role of tabpanel](http://www.w3.org/TR/wai-aria/roles#tabpanel).

The tablist for a [[WTabSet]] with the type `ACCORDION` has the WAI-ARIA property `aria-multiselectable='true'`.

All styling and controller actions are then determined by these WAI-ARIA roles and properties and set and reflect WAI-ARIA states appropriate to the role. An open tab, for example, is predicated solely on its state as reflected in appropriate WAI-ARIA states. An open tab in an ACCORDION has the state aria-expanded="true" and an open tab in a tab set has the state aria-selected="true". This is the sole determinant of the appearance and interaction model of the tab.

  - [WAI-ARIA role of tab](http://www.w3.org/TR/wai-aria/roles#tab);
  - [WAI-ARIA role of tablist](http://www.w3.org/TR/wai-aria/roles#tablist);
  - [WAI-ARIA role of tabpanel](http://www.w3.org/TR/wai-aria/roles#tabpanel);

### Keyboard control

Keyboard interactions of tabs are generally as outlined in [the WAI-ARIA authoring practices](http://www.w3.org/TR/wai-aria-practices/#tabpanel). Most notably for new users unfamiliar with keyboard driving a web application one navigates through a tab list using the arrow keys whereas the TAB key moves out of the tab list.

WComponents does not, at this time, activate tabs when navigating through them with the keys. This is due to continuing support of [[mode `SERVER`|Ajax modes]]. This mode is deprecated and once it is removed activate on navigation will be turned on.

CTRL + UP, CTRL + PAGE_UP and CTRL + PAGE_DOWN are _currently_ implemented as described in [the WAI-ARIA authoring practices](http://www.w3.org/TR/wai-aria-practices/#tabpanel). These are rather controversial and the benefits of support should be weighed against any possible accessibility problems they may cause. It is unlikely that these keystrokes would cause a user to be unable to use their tabbed browser but it is a possibility. Therefore we _may_ remove this support: your input into this is welcome.

## Usability

If a WTab contains mandatory fields is not [open](#the-open-property) then the user _may_ not be aware that the tab contains required fields. This can lead to input errors. When a [[WValidationErrors]] component is sued to display input errors the fields in closed tabs are not able to be accessed from the error list.

We are not in a position to provide a programmatic solution to this as it is a serious design flaw: under no circumstances should mandatory components, or components with other input restrictions, be placed inside tabs. See [[WTabSet]] for more information regarding potential usability issues with tabset and some suggestions of scenarios where tabsets may be useful.

## HTML output

### The tab opener

The tab opener is a [HTML div element](https://html.spec.whatwg.org/multipage/semantics.html#the-div-element). Before WComponents 1.2 the tab opener was a HTML button element. This placed restrictions on what content may be added to the WTab's [[opener component|WDecoratedLabel]].

The following rules are mandatory for a [[tab opener control|WDecoratedLabel]]:

  - the content must include [palpable content](https://html.spec.whatwg.org/#palpable-content-2);
  - the content must include content which is available to assistive technologies, for example if the tab's [[WDecoratedLabel]] contains only an image then that image must have an appropriate 'alt' attribute which indicates the intent and purpose of the tab controller;
  - the content must contain only [phrasing content](https://html.spec.whatwg.org/#phrasing-content-2) which precludes all WComponents which output [[non-phrasing content|WComponent content models#flow-content-which-is-not-phrasing-content]] (this will change in release 1.2 to allow flow content);
  - the content may not contain any [[interactive content|WComponent content models#interactive-components]] or [[labels|WLabel]] (this will change in release 1.2 but it is **strongly** recommended that a tab should not include [[interactive content|WComponent content models#interactive-components]] as this may cause unexpected event propagation or reduced usability).

### The tab content

The tab content is output inside a [HTML div element](https://html.spec.whatwg.org/multipage/semantics.html#the-div-element) and is, therefore, able to accept any other components (except, of course, another [[WApplication]] or HTML form). It is possible to nest [[WTabSet]]s but this may cause usability problems. If a UI requires nested [[WTabSet]]s there _may_ be a problem with the UI design.

## UI Properties

The following are the properties of WTab which are available for manipulation within an application and which have a UI consequence.

### The hidden property

A WTab may be hidden on page load. When hidden the WTab is not available to any compliant user agent. It is present in the source and is not obscured in any way. This property is determined by a [[WSubordinateControl]]. When a WTab is hidden all of its content is hidden.

Setting the hidden property hides the tab opener button and its content. The availability of the content is determined by the [`open` property](#the-open-property).

### The disabled property

A WTab may be disabled on page load. When disabled the WTab will not respond to user input or interaction. A disabled WTab may not be opened. If it is open on page load and in an accordion then the WTab may not be closed. A WTab will also be disabled if its [[WTabSet]] is disabled.

Interactive components in the content of a disabled WTab are **not** automatically disabled.

### The open property

This property indicates whether a WTab is 'open' on page load. If the parent [[WTabSet]]'s type property is `ACCORDION` then zero to all WTabs may be set as open; otherwise only one WTab in the tab set may be open.

When specifying a [[WTabSet]] one must indicate the conditions under which each WTab should be open on initial page load: this may well be that one specific tab is always the default tab. If no WTab is specified as being open then the first WTab will be deemed to be open unless the [[`WTabSet.TabSetType` is `ACCORDION`|WTabSet#the-tabsettype-property]]. When the [[WTabSet]]'s type property is `ACCORDION` is is permissible to have no open tabs.

## Modes and performance

WTab has a Mode property which indicates how the WTab's content is loaded. This mode is determined per WTab **not** per [[WTabSet]]. This is important in ensuring optimal performance of your applications and the mode should be explicitly specified for every WTab. For more information see [[Ajax modes]]. All of the modes described in [[Ajax modes]] are available to WTab.

## Future developments

The following are tab interactions which have been proposed but are not yet implemented:

  - Re-ordering tabs in the client;
  - Adding and removing tabs in the client.

Drag-and-drop re-ordering must be keyboard driveable and adding/removing must use the key combinations specified in the [WAI-ARIA authoring practices](http://www.w3.org/TR/wai-aria-practices/#tabpanel).

If anyone wants to take one or other of these on [raise an enhancement issue](https://github.com/BorderTech/wcomponents/issues) and go for it!

## Related Components

  - [[WTabSet]]
  - [[WPanel]]
  - [[WCollapsible]]

## Further information

  - [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WTab.html);
  - [WAI-ARIA role of tab](http://www.w3.org/TR/wai-aria/roles#tab);
  - [WAI-ARIA role of tablist](http://www.w3.org/TR/wai-aria/roles#tablist);
  - [WAI-ARIA role of tabpanel](http://www.w3.org/TR/wai-aria/roles#tabpanel);
  - [[List of WComponents]].
