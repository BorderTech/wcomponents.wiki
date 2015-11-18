WMessageBox is a component for containing and highlighting feedback messages including WValidationErrors.


## HTML output

WMessageBox outputs a HTML section element and must not be placed in WComponents which must only contain phrasing content.

## The type property

This property indicates the type of messages being displayed. This impacts the appearance and title of the WMessageBox. Available settings are:

* `SUCCESS`;
* `INFO`;
* `WARN`; and
* `ERROR`.

### WValidationErrors
[[WValidationErrors]] outputs a message box identical in appearance to a WMessageBox of type `ERROR`.

## Related Components

* [[WMessages]]
* [[WValidationErrors]]

## Further information

* [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WMessageBox.html);
* [SchemaDoc](https://bordertech.github.io/wcomponents/schema/messageBox_xsd.html);
* [[List of WComponents]].
