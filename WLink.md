WLink is a component for creating links to other resources. WInternalLink is a convenience helper to create a page-internal link to another WComponent based on the target component's id. WContentLink is a convenience helper for creating a 'link' to a pop-up to load a file resource (such as a PDF) supplied by [[WContent]].

## Contents

<!-- TOC depthFrom:2 depthTo:3 withLinks:1 updateOnSave:0 orderedList:0 -->

- [Contents](#contents)
- [WLink, WInternalLink and WContentLink](#wlink-winternallink-and-wcontentlink)
- [Accessibility](#accessibility)
	- [Access Keys](#access-keys)
- [Usability](#usability)
	- [IE on Windows Mobile 8](#ie-on-windows-mobile-8)
- [Creating a link](#creating-a-link)
- [HTML output](#html-output)
	- [Link styles](#link-styles)
	- [Why use buttons](#why-use-buttons)
- [UI Properties](#ui-properties)
	- [renderAsButton](#renderasbutton)
- [The imageUrl property](#the-imageurl-property)
	- [The imagePosition property](#the-imageposition-property)
	- [The disabled property](#the-disabled-property)
	- [The hidden property](#the-hidden-property)
	- [The URL property](#the-url-property)
- [Related components](#related-components)
- [Further information](#further-information)

<!-- /TOC -->

## WLink, WInternalLink and WContentLink

This documentation specifies WLink but all of these same notes apply to WInternalLink and WContentLink which are convenience helpers in the Java API.

## Accessibility

Wlink will be accessible if it is created with a reasonable labelling string - even if this string is not displayed on the final output because an [image](#the-imageurl-property) is displayed as the only content of the link.

``` java
WLink link = new WLink("http://www.example.com", "Example.com");
```

At a bare minimum a WLink must have at least one of:

  - a displayed text label (preferred);
  - a [[toolTip|WComponents toolTip property]] which adequately describes the purpose of the link; or
  - setting the [[accessibleText|WComponents accessibleText property]] property to a value which adequately describes the purpose of the link.

When a Wlink has [[WindowAttributes]] with properties in addition to [[windowName|WindowAttributes#windowName]] the [HTML button element](https://html.spec.whatwg.org/multipage/forms.html#the-button-element) produced to open the pop-up will be marked with the attribute `aria-haspopup="true"`. This is the minimum we can do to help AT users be pre-informed that a button will open a pop-up but it is **not in itself sufficient**. It is best practice to ensure that all users are aware a link (or button) will open a new window (or browser tab) before they invoke it. This is best done in the link text as it is then available to all users.

If a WLink contains an [image](#the-imageurl-property) and the [`imagePosition` property](#the-imageposition-property) is **not** set then the image **must** have adequate `alt` text. This is obtained from the WLink text description.

### Access Keys

A WLink may be given an [[access key|Using Access Keys]] to provide rapid keyboard access. When a user uses an access key to access a WLink the link or button will fire automatically.

## Usability

WLink creates links and links **navigate** to other resources. If a link is followed then the content of the current page may be lost, this may result in a user losing work if they accidentally follow a poorly labelled link. If the WLink navigates to a reference internal to the current page then this issue does not arise, this is also the case for WInternalLink. WContentLink always opens the content in a new window/tab/application and therefore is not subject to this issue.

To mitigate this issue the link can be forced to open in a new window or tab by using a [[WindowAttributes]] sub-component. Unfortunately this causes other usability and accessibility issues and so should be used with care. The minimum requirement for [[WindowAttributes]] is a title for the new window but the [[WindowAttributes]] component supports many properties for determining the browser chrome available in the pop-up window and you should refer to the [[its|WindowAttributes]] documentation.

### IE on Windows Mobile 8

No links will open in a new window/tab on Windows Mobile 8. If your application has an external audience or an audience which includes users of Windows Mobile 8 then it cannot use WLink to open a new tab: all links open in the current tab.

## Creating a link

WLink can be created using a constructor or a [`WLink.Builder`](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WLink.Builder.html). WInternalLink and WContentLink do not have an equivalent `Builder`.

```java
// a WLink which will have its URL and text set separately.
WLink aLink = new WLink();

// a simple link
WLink aLink = new WLink("http://www.example.com", "example.com");

// with WindowAttributes attrib
WLink attributeLink = new WLink("http://www.example.com",
    "example.com", attrib);
```

WInternalLink's constructor accepts another WComponent as the linked component.

``` java
// Given a WSection section with a text heading
WInternalLink linkToSection = new InternalLink(
    section.getDecorationLabel().getText(), section);
```

WContentLink does not take a URL in any of its constructors. It must be associated with a piece of content using [`setContentAccess`](http://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WContentLink.html#setContentAccess-com.github.bordertech.wcomponents.ContentAccess-).

``` java
WContentLink openPdfLink = new WContentLink("Open PDF");
// assume resource located at PATH_TO_PDF
openPdfLink.setContentAccess(new InternalResource(PATH_TO_PDF));
```

Using `WLink.Builder` to create a WLink:

```java
WLink buiderLink = new WLink.Builder("example dot com",
    "http://www.example.com")
    .windowName("examplewindow").build();
```

For more examples of using `WLink.Builder` see [[using WindowAttributes|WindowAttributes#using-windowattributes]].

## HTML output

  - `WInternalLink` will always output a [HTML a element](https://html.spec.whatwg.org/multipage/semantics.html#the-a-element).
  - `WContentLink` will always output a [HTML button element](https://html.spec.whatwg.org/multipage/forms.html#the-button-element).
  - `WLink` will output a [HTML a element](https://html.spec.whatwg.org/multipage/semantics.html#the-a-element) or [HTML button element](https://html.spec.whatwg.org/multipage/forms.html#the-button-element) determined by:

    - if [renderAsButton](#renderasbutton) is `true` then the element will be a [HTML button element](https://html.spec.whatwg.org/multipage/forms.html#the-button-element); else:
    - if the linked resource opens in the same window then the element will be a [HTML a element](https://html.spec.whatwg.org/multipage/semantics.html#the-a-element); else
    - if the linked resource opens in a pop up window and no properties of the pop up are specified in the link's [[WindowAttributes]] sub-component then the element will be a [HTML a element](https://html.spec.whatwg.org/multipage/semantics.html#the-a-element); otherwise
    - the element will be a [HTML button element](https://html.spec.whatwg.org/multipage/forms.html#the-button-element).

### Link styles

A "normal" WLink when rendered as a HTML a element has a simple appearance:

![A link](img/WLink.png)

Stylistically WLink et al appear like [[WButton]] especially with respect to the implementation of [the imageUrl property](#the-imageurl-property) and [the imagePosition property](#the-imageposition-property). When [renderAsButton](#renderasbutton) is true then the button appearance is exactly as per [[WButton]].

When rendered as a [HTML a element](https://html.spec.whatwg.org/multipage/semantics.html#the-a-element) WLink has a `:visited` state which may appear different from an unvisited link.

![A visited link](img/WLink-visited.png)

### Why use buttons

A HTML a element has one purpose and that is to _link to other resources_. According to the HTML5 specification this link may open a new viewport by setting the target attribute of the link. The HTML a element is not designed to undertake actions within the client other than navigation.

The appropriate tool for undertaking a client side action is a HTML button element. Opening a pop-up window with particular parameters (such as size, position or absence of certain browser features) is a scripted action, and therefore the appropriate, and semantically correct, HTML element to undertake this action is a button.

## UI Properties

The following are the properties of WLink which are available for manipulation within an application and which have a UI consequence.

### renderAsButton

This property is used as part of the determination of the element which is output and is the sole determinant of the style applied to that element. If this is `true` then the rendered component will output a button element and it will appear as a button; otherwise it will output an element determined as described above but which will, if a button element, be styled as a link (see [[WButton renderAsLink property|WButton#the-renderaslink-property]] for visual samples of this).

![WLink with renderAsButton true](img/WLink-button.png)

## The imageUrl property

This property is used to set an image as the content of the link. Any image may be used and it is output as a [HTML img Element](https://html.spec.whatwg.org/multipage/embedded-content.html#the-img-element). If this property is set and [imagePosition](#the-imageposition-property) is not set the image will be the only content of the WLink and the text description of the link is used as the 'alt' attribute of the image and **must be set**.

  - link with image:

  ![Link with image](img/WLink-image.png)

  - with [renderAsButton](#renderasbutton) `true`:

  ![Link with image and button style](img/WLink-button-image.png)

```java
WLink imageLink = new WLink(SOME_URL);
imageLink.setImage(new ImageResource(PATH_TO_IMAGE, IMAGE_DESCRIPTION));
```

### The imagePosition property

This property allows the image to co-exist with text content. It has four available values:

  - `NORTH` - the image will appear centred above the link text;
  - `EAST` - the image will appear to the right of the link text;
  - `SOUTH` - the image will appear centred below the link text; and
  - `WEST` - the image will appear to the left of the link text.

WLink with the imagePosition property set has appearance identical to [[WButton|WButton#the-imageposition-property]].

```java
// To place an image to the 'west' of the link text
WLink imageLink = new WLink(SOME_URL, LINK_TEXT);
imageLink.setImage(new ImageResource(PATH_TO_IMAGE, IMAGE_DESCRIPTION));
imageLink.setImagePosition(WLink.ImagePosition.WEST);
```

### The disabled property

A WLink may be disabled on page load. When disabled the WLink will not respond to user input or interaction.

This property may be used in conjunction with [[WSubordinateControl]] controls to enable or disable content without making another server call.

#### Disabled links

HTML a elements do not support a disabled state. The WComponents framework does allow links to be disabled and uses the `aria-disabled` state. A WLink which outputs a [button element](#html-output) and is in a disabled state is in a HTML disabled state whether is it styled as a link or as a button.

  - disabled link:

  ![Disabled link](img/WLink-disabled.png)

  - with [renderAsButton](#renderasbutton) `true`:

  ![Disabled Link with button style](img/Wlink-button-disabled.png)

### The hidden property

A WLink may be hidden on page load. When hidden the WLink is not available to any compliant user agent. It is present in the source and is not obscured in any way. This property is determined by a [[WSubordinateControl]].

### The URL property

This property is used to set the location of the WLink's target resource. It is a required property with no default and must be explicitly specified for each instance of a WLink in the application.

For WLink the url may be specifed on a constructor or by the property accessor.

```java
// given WLink link
link.setUrl("http://www.example.com");
```

For WInternalLink the url is a reference to a target component.

```java
// given WInternalLink link and target WComponent component
link.setReference(component);
```

For WContentLink the url is set by reference to an implementation of the [ContentAccess interface](http://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/ContentAccess.html) (such as [[InternalResource]]).


```java
// given WContentLink link and InternalResource file
link.setContentAccess(file);
```

## Related components

  - [[WindowAttributes]]
  - [[WButton]];
  - [[WMenuItem]] may be used to create links within a [[WMenu]].

## Further information

  - [JavaDoc - WLink](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WLink.html);
  - [JavaDoc - WInternalLink](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WInternalLink.html);
  - [JavaDoc - WContentLink](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WContentLink.html);
  - [HTML Specification: the a element](https://html.spec.whatwg.org/multipage/semantics.html#the-a-element);
  - [HTML Specification: the button element](https://html.spec.whatwg.org/multipage/forms.html#the-button-element);
  - [[List of WComponents]].
