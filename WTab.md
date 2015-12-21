WTab is a component for creating a single tab within a WTabSet. For each WTab a tab opener control will be created along with a panel for the tab's content.

![A tab set with several tabs](img/WTabSet-top.png)


![An accordion with several tabs](img/WTabSet-accordion.png)


## HTML output

### The tab opener

The tab opener is a HTML button element. This places restrictions on what content may be added to the WTab's [[WDecoratedLabel]] which is the WComponent which is used to generate the button and its content.

The following rules are mandatory for a tab opener control:

* the content must include [palpable content](https://html.spec.whatwg.org/#palpable-content-2);
* the content must include content which is available to assistive technologies, for example if the tab's [[WDecoratedLabel]] contains only an image then that image must have an appropriate 'alt' attribute which indicates the intent and purpose of the tab controller;
* the content must contain only [phrasing content](https://html.spec.whatwg.org/#phrasing-content-2) which precludes all WComponents which output [[non-phrasing content|WComponent content models]];
* the content may not contain any interactive content or [[labels|WLabel]].

### The tab content

The tab content is output inside a HTML div element, therefore it is able to accept any type of content.

## Accessibility of tabs

Each tab opener has a [WAI-ARIA role of tab](http://www.w3.org/TR/wai-aria/roles#tab) and all of these for a given [[WTabSet]] are output into a container with the [WAI-ARIA role of tablist](http://www.w3.org/TR/wai-aria/roles#tablist)). The tab content is output into a container with a [WAI-ARIA role of tabpanel](http://www.w3.org/TR/wai-aria/roles#tabpanel).

The tablist for a [[WTabSet]] with the type ACCORDION has the WAI-ARIA property aria-multiselectable='true'.

All styling and controller actions are then determined by these WAI-ARIA roles and properties and set and reflect WAI-ARIA states appropriate to the role. An open tab, for example, is predicated solely on its state as reflected in appropriate WAI-ARIA states. An open tab in an ACCORDION has the state aria-expanded="true" and an open tab in a tab set has the state aria-selected="true". This is the sole determinant of the appearance and interaction model of the tab.

## Usability issues with WTab

If a WTab contains mandatory fields and does not have its open property set "true" then the user may not be aware that the tab contains required fields. This can lead to input errors. When a [[WValidationErrors]] component is sued to display input errors the fields in closed tabs are not able to be accessed from the error list.

We are not in a position to provide a programmatic solution to this as it is a serious design flaw: under no circumstances should mandatory components, or components with other input restrictions, be placed inside tabs.

## UI Properties

The following are the properties of WTab which are available for manipulation within an application and which have a UI consequence. A separate section is included for the mode property which has performance and usability consequences but does not change the appearance or interactive state of a tab.

### The hidden property

A WTab may be hidden on page load. When hidden the WTab is not available to any compliant user agent. It is present in the source and is not obscured in any way. This property is determined by a [[WSubordinateControl]]. When a WTab is hidden all of its content is hidden.

#### Hidden is not closed
Setting the hidden property hides the tab opener button and its content. The availability of the content is determined by the open property.

### The disabled property

A WTab may be disabled on page load. When disabled the WTab will not respond to user input or interaction. A disabled WTab may not be opened. If it is open on page load and in an accordion then the WTab may not be closed.

A WTab will also be disabled if its [[WTabSet]] is disabled.

Interactive components in the content of a disabled WTab are **note** automatically disabled.

### The open property

This property indicates whether a WTab is 'open' on page load. If the parent [[WTabSet]]'s type property is `ACCORDION` then zero to all WTabs may be set as open; otherwise only one WTab in the tab set may be open.

When specifying a WTabSet you must indicate the conditions under which each WTab should be open.

## Tab modes and performance optimisation

WTab has a Mode property which indicates how the WTab's content is loaded. This mode is determined per WTab and not per WTabSet. This is important in ensuring optimal performance of your applications and the mode should be explicitly specified for every WTab.

The following Modes are supported:

* CLIENT in which the content is always present on page load and opening the tab does not involve any interaction with the server.
* LAZY in which the content is only present if the tab is open. The content will be fetched using AJAX if and when the tab is first opened. Once the tab has been opened the content is kept for the life of the page.
* DYNAMIC in which the content is only present if the tab is open. The content will be fetched using AJAX if and each time the tab is opened.
* EAGER in which the content is not present on page load. The content will be fetched using AJAX as the page loads and in a separate request. It is loaded into the tab's content panel as soon as it is available. Once the content is loaded it is kept for the life of the page.

For more information about Modes, performance implications, and determining the correct mode to specify see [[Ajax modes]].

## Related Components

* [[WTabSet]]
* [[WPanel]]
* [[WCollapsible]]

## Further information

* [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WTab.html);
* [SchemaDoc](https://bordertech.github.io/wcomponents/schema/tab_xsd.html);
* [WAI-ARIA role of tab](http://www.w3.org/TR/wai-aria/roles#tab);
* [WAI-ARIA role of tablist](http://www.w3.org/TR/wai-aria/roles#tablist);
* [WAI-ARIA role of tabpanel](http://www.w3.org/TR/wai-aria/roles#tabpanel);
* [[List of WComponents]].
