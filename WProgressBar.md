WProgressBar is a component for creating progress bars or progress bar emulators in non-HTML5 compliant user agents.

## HTML output

WProgressBar outputs a HTML progress element containing a set of nested HTML span elements with appropriate roles and attributes to provide accessible progress indicator emulation in non-conforming user agents.

The progress element, like the button element, is allowed to be styled by the browser so as to maximise usability. It is considered that the user of a particular browser will have maximum familiarity with the controls of that browser.

## UI Properties

The following are the properties of WProgressBar which are available for manipulation within an application and which have a UI or interaction consequence.

### The type property

This property indicates the rendering type for the WProgressBar and is analogous to setting its size. WProgressBar currently supports two fixed sizes which are determined by the user agent using the common (except IE 11) native size of 1em high and 10ems wide:

* `NORMAL`: uses the normal font size; and
* `SMALL`: uses a smaller font size.

### The value property

This property indicates the current point in the progress and is most usually determined programatically but may be specified explicitly. It must be greater than or equal to ZERO (0) and less than or equal to the value of the max property.

### The max property

This property indicates the total number of steps in the process to which the progress bar relates. It is commonly determined programatically but may be specified. It must be greater than ZERO (0). If this property is not defined the PROGRESS element will animate in some browsers.

### The output property

This property is used to indicate how the output of the progress bar should be indicated in non-HTML5 compliant user agents and in the toolTip of HTML5 compliant user agents. The available settings for this property are:

* `FRACTION` in which the output is expressed as value followed by the string `/` followed by max; or
* `PERCENT` in which the output is expressed as value as a percentage of max;

This property is not visible in user agents which support the HTML5 progress element.

### The hidden property

A WProgressBar may be hidden on page load. When hidden the WProgressBar is not available to any compliant user agent. It is present in the source and is not obscured in any way. This property is determined by a [[WSubordinateControl]]. If a WProgressBar is hidden then any [[WLabel]] associated with it is also hidden.

### The toolTip property

The toolTip property is an optional piece of text which can be used to provide a title attribute to the WProgressBar's output element. This is then exposed in some user agents as a hover-effect "tool tip". The toolTip will always contain the string equivalent of the calculation of the output property.

## Further information

* [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WProgressBar.html);
* [SchemaDoc](http://bordertech.github.io/wcomponents/schema/progressBar_xsd.html);
* [[List of WComponents]].
