WApplication is the fundamental WComponent of each application. All WComponents in an application are added to WApplication or a descendant of WApplication. WApplication is not able to be specified or manipulated directly. It does, however, have some properties which have an impact on interaction.
<!-- TOC depthFrom:2 depthTo:4 withLinks:1 updateOnSave:0 orderedList:0 -->

- [HTML output](#html-output)
- [UI-related Properties](#ui-related-properties)
	- [The unsavedChanges property](#the-unsavedchanges-property)
	- [The defaultFocusId property](#the-defaultfocusid-property)
		- [Setting default focus](#setting-default-focus)
		- [Specifying default focus](#specifying-default-focus)
- [Further information](#further-information)

<!-- /TOC -->
## HTML output

WApplication outputs a [HTML form element](https://html.spec.whatwg.org/multipage/forms.html#the-form-element).

## UI-related Properties

### The unsavedChanges property

This property should be set if the current process is the second or subsequent step of a multi step process and the first step has not yet been committed to the database. If this property is set and a user triggers a [[WButton]] or [[WMenuItem]] with its `cancel` property set they will receive the unsaved changes warning even if they have not made any changes to the current page.

``` java
// assume WApplication application has been instantiated

// to set the unsavedChanges property
application.setUnsavedChanges(true);

// to clear the unsavedChanges property
application.setUnsavedChanges(false);
```

### The defaultFocusId property

This property sends a message to the user agent that after loading the page a specific component should be given focus. This is set automatically under some conditions.

#### Setting default focus

Default focus is **not** set directly on an instance of WApplication: the component to be focussed is set by calling `component.setFocussed()` (see com.github.bordertech.wcomponents.AbstractWComponent for JavaDoc). This should be done as late as possible in the cycle so that it is not overridden by the inbuilt focus management: `preparePaintComponent` is the recommended place for calling `setFocussed()`.

If `setFocussed()` is called on a container component or any component which cannot receive focus then the UI theme will attempt to determine what should receive focus. For container components this is usually the first focusable element inside the container.

A screen load triggered from a [[WButton]], [[WCollapsible]] or [[WTab]] will attempt to re-focus the trigger component if it is still in the UI of the subsequent screen.

See [[WAjaxControl]] for information regarding setting focus after an AJAX action.

#### Specifying default focus

You should specify the default focus point for every screen in your application and every state of the screen. The default focus point must comply with accessibility requirements. In may cases there will not (or should not) be a default focus point for first load of a screen.

## Further information

* [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WApplication.html);
* [SchemaDoc](https://bordertech.github.io/wcomponents/schema/application_xsd.html);
* [HTML Specification](https://html.spec.whatwg.org/multipage/forms.html#the-form-element);
* [[List of WComponents]].
