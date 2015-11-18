WImage is a component for adding content images to an application. WImage outputs a HTML img element and may be placed in the content of any other WComponent.

## UI Properties

The following are the properties of WImage which are available for manipulation within an application and which have a UI or interaction consequence.

### The alt property

This property sets the HTML img element's `alt` attribute. This is a mandatory attribute in the HTML5 specification for all images with a content implication and is required to provide a text alternative to indicate the content and purpose of the image (see the HTML5 specification and WCAG 2.0 guidelines).

If the image is part of the page content (such as an identification photograph) then the `alt` property **must** be specified and **specified appropriately**. The `alt` property is expected to provide a text equivalent for the image, not a complete description. The text equivalent should be as brief as possible whilst still supplying the information needed so that the page's meaning does not change if the image is replaced by its text equivalent.

What constitutes an appropriate text equivalent is dependent upon context. The important factor is that your users must not lose any information or meaning if they are not able to view the image. So for the identification photograph example mentioned above an appropriate text alternative may be something along the lines of 'a full face identification photograph of person's name'. Complex images and charts may require more detailed information. For an image with significant content implications, such as a graph or chart, it may be more appropriate to provide a visible caption for the image and supply a short pointer to the caption in the alt property. For this you should use [[WFigure]].

As mentioned before if your image is purely decorative with no content implication at all then it **must** have its alt property explicitly specified as "" (an empty string).

### Size related properties

The image may have its default size and proportions modified using the width and/or height properties. These properties are usually determined by inspection of the image but may be over-ridden. If you require an override of the image size you must specify width and /or height explicitly and provide a reason why the image cannot be supplied in the desired size.

#### size overrides considered harmful
There are **no** circumstances where it is not better to have an image of the correct size rather than resizing an existing image in the browser. User agents may choose to ignore image size overrides or may give the user the option to rescale the image to the original size.

If exactly one of the height or width property then the image will scale proportionally.

#### The height property

This property allow you to adjust the apparent height of the image in the user agent. It is interpreted as pixels.

#### The width property

This property allow you to adjust the apparent width of the image in the user agent. It is interpreted as pixels.

#### Image distortion caused by proportionally mismatched width and height

If the `width` and `height` properties are both set, and the proportion of width to the image's original width is not exactly the same as height to its original height then the image will be distorted.

### The hidden property

A WImage may be hidden on page load. When hidden the WImage is not available to any compliant user agent. It is present in the source and is not obscured in any way. This property is determined by a [[WSubordinateControl]].

## Related components

* [[WFigure]]

## Further information

* [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WImage.html);
* [SchemaDoc](https://bordertech.github.io/wcomponents/schema/image_xsd.html);
* [HTML Specification](https://html.spec.whatwg.org/multipage/embedded-content.html#the-img-element);
* [[List of WComponents]].
