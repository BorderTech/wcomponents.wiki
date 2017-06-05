WPrintButton is a component for printing the current screen. It is a client-only print and the output is determined by the user's print and browser settings.

## Contents

<!-- TOC depthFrom:2 depthTo:4 withLinks:1 updateOnSave:1 orderedList:0 -->

- [Contents](#contents)
- [Creating a WPrintButton](#creating-a-wprintbutton)
- [Accessibility](#accessibility)
	- [Access Keys](#access-keys)
	- [Setting a tool tip](#setting-a-tool-tip)
- [HTML output](#html-output)
- [Related components](#related-components)
- [Further information](#further-information)

<!-- /TOC -->

## Creating a WPrintButton

WPrintButton has two constructors: use of the default constructor will result in the [[default text|InternalMessages]] (`Print` in English) being set on the button.

``` java
// a default WPrintButton
WPrintButton button = new WButton();

// a WPrintButton with a specific text label
WButton button = new WButton("Print this page");
```

## Accessibility

WPrintButton will be accessible if it is created with a reasonable labelling string - even if this string is not displayed on the final button because an [image](#images-in-buttons) is displayed as the only content of the button.

``` java
WPrintButton printButton = new WPrintButton("Print");
```

At a bare minimum a WPrintButton must have at least one of:

- a displayed text label (preferred);
- a [[toolTip|WComponents toolTip property]] which adequately describes the purpose of the button; or
- setting the [[accessibleText|WComponents accessibleText property]] property to a value which adequately describes the purpose of the button.

For detailed information and methods to ensure your WPrintButtons are always accessible see [[WButton accessibility]].

### Access Keys

A WPrintButton may be given an [[access key|Using access keys]] to provide rapid keyboard access.

### Setting a tool tip

See [[toolTip|WComponents toolTip property]].

## HTML output

WPrintButton will output a [HTML button element](https://html.spec.whatwg.org/multipage/forms.html#the-button-element). This is an interactive, form bound control and therefore may not be used in any context where the content model forbids this content category. The allowed content of WPrintButton is a String label and optional image.

Refer to the information on [[WButton]] for more details about creating and adding content to a WPrintButton and the properties available. The following aspects of [[WButton]] are not applicable to WPrintButton:

- WPrintButton may not be associated with an [[Action|WButton#adding-a-button-action]], [[ValidatingAction|WButton#specifying-validation]] or [[UI command|WButton#invoking-ui-commands]].
- Invocation confirmation using either the [[`cancel` property|WButton#the-cancel-property]] or [[`msg` property|WButton#the-msg-property]] is not possible (or required) with WPrintButton.
- WPrintButton may not act as a trigger for a [[WAjaxControl]], [[WPopup]] or [[WDialog]].

## Related components

- [[WButton]]
- [[WComponent form controls]]

## Further information

- [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WPrintButton.html);
- [[List of WComponents]].
