[[WButton]] may appear to contain _only_ an image. This is done by adding an [[image|WImage]] to the [[WButton]] but not using `setImagePosition` to describe the positional relationship between the image and the text content.

When this is done the WButton **must** still contain some "alternate" text: the text equivalent of the image which describes the purpose of the button.

The following methods describe a way to make an accessible button which contains only an image such as: ![button containing an image](img/WButton_image_only.png).

## Using hidden text
The easiest **and best** way to ensure the [[WButton]] contains an accesssible text equivalent is to instantiate the [[WButton]] with a string as if it was not going to have an image. THe following code snippet show an example of this.

``` java
WButton button = new WButton("Mark as OK");
button.setImage("/image/tick.png");
```

## Using the button's title attribute
The HTML title attribute of the button may be used to provide the text equivalent and retain WCAG 2.0 compliance. This may be sub-optimal for some combinations of browser and assistive technology but is generally supported. The advantage of this method is that the text is exposed to mouse users on hover as well as to users reliant on certain AT. This is done using the `setToolTip` method.

``` java
WButton button = new WButton();
button.setImage("/image/tick.png");
button.setToolTip("Mark as OK");
```

## Using "Accessible Text"
Using `setAccessibleText` the transformed button element will have an aria-label attribute. This is technically WCAG compliant but is not universally supported. This _may_ be better than using `setToolTip` for some use cases and support for aria-label is improving.

``` java
WButton button = new WButton();
button.setImage("/image/tick.png");
button.setAccessibleText("Mark as OK");
```

## Using WImage description

The image on a [[WButton]] may be set using a [[WImage]] rather than a string reference to a resource. In this case the [[WImage]] should have a dscription which describes the purpose of the button rather than the appearance of the image. The only reason one would do this is to use a specific [[WImage]] (separately) in different contexts or have it instantiated in a separate class and then accessed by the WButton. The need to describe the WImage based on its final intent rather than based on its image content makes this potentially problematic.

``` java
WButton button = new WButton();
WImage buttonImage = new WImage("/image/tick.png", "Mark as OK");
button.setImage(buttonImage.getImage());
```

## Opening a WPopup
If a control opens a new window or other pop-up mechanism (such as a [[WDialog]]) this must be made known to the user. This is done using the attribute `aria-haspopup` with the value `true`.

If a [[WButton]]'s Action will open a [[WPopup]] on the next page load or within the content of an Ajax action then the existance of this pop-up is not apparent to the client code and therefore WButton **must** be flagged as opening a popup. This is done using `setPopupTrigger(true)`.

``` java
// button to open help window:
WButton button = new WButton("Help");
button.setPopupTrigger(true);
```

## See also
* [[Accessibility]]
* [[WButton]]
* [Web Content Accessibility Guidelines](https://www.w3.org/TR/WCAG20/)
