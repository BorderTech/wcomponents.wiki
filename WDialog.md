WDialog is a component for creating a dialog box. This is a floating element which forms part of the underlying form and can be used to display content in isolation from the form. A dialog is not able to be moved out of the current viewport, unlike a popup window.

A dialog may be modal which prevents the user interacting with the underlying form whilst it is open, or non-modal which does not prevent the user interacting with the underlying form.

**You probably shouldn't use dialogs.**

<!-- TOC depthFrom:2 depthTo:4 withLinks:1 updateOnSave:0 orderedList:0 -->

- [When to use WDialog](#when-to-use-wdialog)
- [Accessibility](#accessibility)
	- [Dialog title](#dialog-title)
	- [Keyboard interactions with dialogs](#keyboard-interactions-with-dialogs)
		- [Closing a dialog](#closing-a-dialog)
		- [Resizing a dialog](#resizing-a-dialog)
		- [Moving a dialog](#moving-a-dialog)
		- [Maintaining focus in a dialog](#maintaining-focus-in-a-dialog)
	- [Dialog focus](#dialog-focus)
	- [Default submit and dialogs](#default-submit-and-dialogs)
- [Opening a dialog](#opening-a-dialog)
	- [Preferred opening method](#preferred-opening-method)
	- [Dialog focus](#dialog-focus)
- [Dialog position](#dialog-position)
- [Dialog interactions](#dialog-interactions)
	- [Interacting with dialog content](#interacting-with-dialog-content)
	- [Closing a dialog](#closing-a-dialog)
- [HTML output](#html-output)
- [Styling WDialog](#styling-wdialog)
- [UI Properties of WDialog](#ui-properties-of-wdialog)
	- [The width property](#the-width-property)
	- [The height property](#the-height-property)
		- [Scroll point dichotomy](#scroll-point-dichotomy)
	- [The modal property](#the-modal-property)
	- [The title property](#the-title-property)
- [Mobile implementations.](#mobile-implementations)
- [Further information](#further-information)

<!-- /TOC -->

## When to use WDialog
In a nutshell: pretty much never.

It is important to carefully consider the interactions which are being modelled before choosing to design with a dialog. To quote from Google:

> Dialogs inform users about critical information, require users to make decisions, or encapsulate multiple tasks within a discrete process. Use dialogs sparingly because they are interruptive in nature—their sudden appearance forces users to stop their current task and refocus on the dialog content. Not every choice, setting, or detail warrants such interruption and prominence.

Alternatives to dialogs include simple menus or inline expansion within the current content area. Both approaches present information or options while maintaining the current context and are less disruptive.

## Accessibility

It should be noted that there is a specific accessibility requirement that a user should be able to close a dialog without taking any action. It is not sufficient to include a [[WButton]] in the dialog to cancel operation (though one may be included). WDialog will always provide a close button and a keyboard mapping to the `ESCAPE` key which will cause the dialog to close without taking any further action. This includes not making any further calls to the application server. This is explicit in the W3C guidelines and is **non-negotiable**.

### Dialog title

Each dialog **must** have a title which provides adequate description of the purpose of the dialog.

### Keyboard interactions with dialogs

The [WAI-ARIA guide for dialog widgets](http://www.w3.org/TR/wai-aria-practices/#dialog_modal) stipulates some recommended key mappings. These are applied to WDialog where possible but are all able to be implemented if the dialog content has a default [[WButton]].

#### Closing a dialog

When a dialog has focus the `ESCAPE` key will close the dialog without taking further action as stipulated in the WAI-ARIA recommendations for the dialog widgets ([modal](http://www.w3.org/TR/wai-aria-practices/#dialog_modal) and [non-modal](http://www.w3.org/TR/wai-aria-practices/#dialog_nonmodal)).

#### Resizing a dialog

Dialogs are presented full screen on small viewports.

On larger viewports they may be set to a specific size or scaled to their content; in either case the user may choose to resize any dialog. The rest of this section applies only to larger viewports.

A dialog may be resized using the arrow keys when the resize handle in the dialog footer has focus. The LEFT arrow will reduce the width of the dialog, the RIGHT arrow will increase the width of the dialog, the UP arrow will reduce the height of the dialog and the DOWN arrow will increase the size of the dialog.

The dialog will have a maximise/restore button in the dialog header. This is a toggle button. When maximised the dialog should fill the viewport.

A dialog should not resize to be larger than the viewport. If a dialog is resized then the viewport reduced to a size smaller than the dialog then the dialog should resize to fill the new viewport dimensions.

#### Moving a dialog

When a dialog is presented in a mobile browser it will be displayed full screen and may not be moved.

On larger viewports the user may choose to move any dialog. A user can move a dialog by using the arrow keys when the dialog header has focus. The dialog will move in the direction of the arrow key pressed. A dialog will not move in such a way as part of its content box is outside of the viewport.

#### Maintaining focus in a dialog

A dialog will grab and maintain focus. `TAB` and `SHIFT + TAB` will move between focusable items inside the dialog but not allow focus to shift outside of the dialog. If the dialog is **not** modal the user may switch focus from the dialog to the underlying application using [`F6`](http://www.w3.org/TR/wai-aria-practices/#dialog_nonmodal).

### Dialog focus

When a dialog opens it **must** grab focus and place focus in the first focusable component within the dialog **not** within the dialog content. When a dialog closes it **must** return focus to the component which had focus before the dialog opened. This is usually the [[WButton]] used to open the dialog.

### Default submit and dialogs

If a dialog has editable content then a [[WButton]] should be included in the dialog content. This [[WButton]] should be specified as the default submit button for the dialog content. In this way the `ENTER` key will activate this default [[WButton]] if the user is interacting with a form control which allows submit on `ENTER`.

## Opening a dialog

There are two methods of opening a dialog. If the dialog contains a [[WButton]] (not in the dialog content) then this button will open the dialog. If the WDialog does not include the launching [[WButton]] then it will automatically open on page load, however if the dialog is dismissed then it will not be able to be reopened. A dialog with a launching button may be set to open on page load using the open property, obviously these dialogs will be able to be reopened if dismissed as they have an opener button.

The dialog's content is fetched using an AJAX request each time the dialog opens.

### Preferred opening method

It is **strongly** recommended that a WDialog be opened using the opener [[WButton]]. This is by far the most efficient mechanism for opening a dialog. Opening a dialog from a [[WButton]] in this way is the only way to open a dialog which is guaranteed to meet accessibility requirements. In future releases of WComponents a dialog which is set to automatically open on page load may be flagged as being in an invalid state.

If a dialog **must** be opened on page load or through an Ajax response then the [[WButton]] used to create the interaction **must** have its [[`popup`|WButton#the-popup-property]] property set `true`.

### Dialog focus

When a dialog opens it must place focus in the first focusable component within the dialog **not** within the dialog content. If a dialog contains a [[WAjaxControl]] which targets some item within the dialog's content; and if the response from invoking this [[WAjaxControl]] contains a focus request then this focus request will be honoured if no other control has focus including the control (such as a [[WButton]]) which invoked the AJAX transaction.

## Dialog position

A WDialog will always open centered in the viewport but offset vertically slightly towards the top. The user may reposition the dialog by dragging the title bar or using keyboard shortcuts. The dialog may not be repositioned totally outside of the viewport. On small viewports the dialog will always be presented full-screen.

## Dialog interactions

A modal dialog will attempt to prevent a user interacting with the underlying page. It is not, however, able to prevent a user interacting with the browser chrome. This may cause some usability issues when a modal dialog is open. For example the underlying page will scroll independently of the dialog content. The dialog's position is fixed (wherever the user puts it) and the content of the underlying form may scroll beneath the dialog's screen underlay. This is expected behaviour and is not a flaw in WDialog.

### Interacting with dialog content

The dialog's content forms part of the underlying form. The dialog is merely a positioned and styled container for that content. If a user changes a field in the dialog then that value will be returned to the server as part of the form payload. If a user interacts with a [[WButton]], [[WCancelButton|WButton]], [[WConfirmButton|WButton]], [[WMenuItem]] or any item which is set to submit on change then the content of the dialog and the content of the underlying form will be submitted. If the user interacts with a [[WLink]] which does not open a pop up window then the whole page will navigate, not just the dialog content.

[[WInternalLink|WLink]] cannot be used to access specific parts of a dialog's content as the whole dialog is removed from the page flow. A link to the top of the page may cause scrolling of the underlying page but will not move the focus point to the top of the dialog content.

### Closing a dialog

A dialog can be closed by clicking the close icon in the title bar or pressing the `ESCAPE` key. Placing a [[WButton]] or [[WCancelButton|WButton]] in the dialog content labelled "close" is misleading as it will cause the form containing the dialog to submit to the server, not just close the dialog.

If a [[WButton]] inside the dialog is a trigger for a [[WAjaxControl]] and the target(s) of that [[WAjaxControl]] are **all** in the form underlying the dialog then triggering the [[WButton]] will close the dialog then trigger the Ajax request.

## HTML output

A WDialog outputs a HTML dialog element which holds the dialog content. An optional [[WButton]] can be included in the dialog (external from the dialog content). This is used to show the dialog and is the _recommended_ way to open a dialog.

Any WComponent except another [[WApplication]] may be added to the content of a WDialog.

The dialog element of a WDialog is appended to the form element after all other content. The opener [[WButton]] is placed in-situ at the place where the WDialog is added to the component tree. Therefore whilst any component may be added to the content of a WDialog and a WDialog without a launch button may be placed anywhere in the component tree a WDialog with a launch button may not be placed in any WComponent which cannot contain [[interactive content|WComponent content models#interactive-components]].

## Styling WDialog

WDialog may be styled using [[application specific CSS|Adding custom CSS]] based on the dialog element or a class name. It is **strongly** recommended that you avoid this and do not attempt to style the size of a dialog.

A dialog will open in the middle of the viewport but may be offset towards the top. The preferred size of the dialog may be set, this is the size of the dialog when it is first opened. All dialogs are resizeable. Resizing can be undertaken by dragging the resize handle in the lower right corner of the dialog or by using keyboard shortcuts whilst the resize handle has focus.

## UI Properties of WDialog

The following are the properties of WDialog which are available for manipulation within an application and which have a UI consequence.

### The width property

This sets the initial width for a dialog. This is the width of the dialog when it is first opened and may be adjusted by the user. If the set `width` is larger than the viewport width then the initial width of the dialog will equal the viewport width. This means a dialog _should_ never be wider than the user's screen.

If the content of the dialog is wider than this setting the dialog will not automatically resize: the content will wrap or a horizontal scroll bar may appear within the dialog depending upon the wrap point of the content. For example a wide [[WDropdown]] will cause scrolling whereas a [[ColumnLayout|WPanel ColumnLayout]] will wrap.

In small viewports dialogs always fill the viewport.

If `width` is not set the browser will attempt to set a width appropriate to the content. This may not be possible, depending on the dialog content. It is recommended that a width _always_ be set.

### The height property

This sets the initial height for a dialog. This is the height of the dialog when it is first opened and may be adjusted by the user. If the set height is larger than the larger value of the viewport height then the initial height of the dialog will equal the viewport height.

If the content of the dialog is longer than the height (or available height) a vertical scroll bar _may_ appear within the dialog. Scrolling the dialog is independent of scrolling the underlying page.

In small viewports open dialogs always fill the viewport.

If `height` is not set the browser will attempt to set a height appropriate based on the content and this is usually feasible: it is recommended that a height is _rarely_ set.

#### Scroll point dichotomy

When a dialog's content is longer than the minimum or user-set height then the dialog content will have a scrollbar. This is independent of any page-level scroll bar. The content which is scrolled when the using the mouse wheel or similar tool for scrolling, depends upon the mouse position not the cursor point. Even if the mouse is over the dialog content the underlying page will scroll if the scroll limit of the dialog content is reached. Therefore there may be a disconnect between wheat the user thinks they are doing and what they are actually doing.

To minimise the risk of this it is strongly recommended that a WDialog be used for small, discrete piece of data and the dialog `height` property be left unset or set to a value appropriate to that content.

### The modal property

This is a Boolean property which if set to `true` makes the dialog pseudo-modal. This means that we make every possible attempt to ensure that the focus point stays inside the dialog and that the user is not able to interact with the underlying form. We are able to prevent access to controls in the underlying form but we are not able to prevent access to the browser chrome in all browsers.

### The title property

This property sets the title of the dialog. It is an accessibility requirement that this property be set. If the dialog title is not specified the dialog will have the title "Untitled dialog".

## Mobile implementations.

When presented in a mobile or tablet the dialog may appear differently. Most commonly all dialogs may be rendered full screen and not allow resizing or moving so as to maximise the usability of the dialog on a small screen.

## Further information

* [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WDialog.html);
* [HTML Specification](https://html.spec.whatwg.org/multipage/forms.html#the-dialog-element);
* [[List of WComponents]].
