**WFileWidget** is a component for creating file upload fields. **WMultiFileWidget** is a component for creating a multi file upload tool and their associated file management list. All of this documentation applies to both except where explicitly stated otherwise.

<!-- TOC depthFrom:2 depthTo:4 withLinks:1 updateOnSave:0 orderedList:0 -->

- [HTML output](#html-output)
	- [Read only mode](#read-only-mode)
- [UI Properties](#ui-properties)
	- [The acceptedMimeTypes property](#the-acceptedmimetypes-property)
	- [The maxFileSize property](#the-maxfilesize-property)
	- [The maxFiles property](#the-maxfiles-property)
		- [Potential point of failure](#potential-point-of-failure)
	- [The useThumbnails property](#the-usethumbnails-property)
	- [The thumbnailSize property](#the-thumbnailsize-property)
	- [The dropzone property](#the-dropzone-property)
	- [The disabled property](#the-disabled-property)
	- [The hidden property](#the-hidden-property)
	- [The readOnly property](#the-readonly-property)
	- [The toolTip property](#the-tooltip-property)
	- [The required property](#the-required-property)
- [Access Keys](#access-keys)
- [Dropping files to upload](#dropping-files-to-upload)
- [Related components](#related-components)
- [Further information](#further-information)

<!-- /TOC -->

## HTML output
WFileWidget outputs a HTML input element of type="file".

WMultiFileWidget outputs a HTML fieldset element containing form-related interactive content and must not be used in any context which forbids this content category.

### Read only mode
When in read-only mode the WFileWidget will output a HTML span element.

When in read-only mode the WMultiFileWidget will output a HTML div element containing one or more lists of the uploaded files (if any) as determined by the `useThumbnails` property. This is non-phrasing content.

## UI Properties
The following are the properties of WFileWidget which are available for manipulation within an application and which have a UI or interaction consequence.

### The acceptedMimeTypes property
This is a list of all MIME types which may be uploaded using the WFileWidget. This is an optional property with no default. If nothing is specified then any file type may be uploaded. If your application is required to limited the types of files uploaded then this must be explicitly specified for each WFileWidget.

Valid values for this property are:

* the string `"audio/*"`;
* the string `"video/*"`;
* the string `"image/*"`;
* any valid MIME type with no parameters (see [RFC 2616 s3.7](http://tools.ietf.org/html/rfc2616#section-3.7)); or
* any comma separated combination of these.

If the user attempts to upload a file which is in conflict with this setting they will receive an error message indicating the file type is not supported and cannot be uploaded.

### The maxFileSize property

This specifies the largest file size (in bytes) allowed by the WFileWidget. This is an optional property with no default. If not specified the largest file size will be determined by the host web server application. It is recommended that this property be specified for each WFileWidget in your application.

If the user attempts to upload a file which is in conflict with this setting they will receive an error message indicating the file is too big and cannot be uploaded.

### The maxFiles property

This property determines how many files may be uploaded using a single WMultiFileWidget. This is an optional property with no default setting. The consequence of this property is:

if this property is not specified then the WMultiFileWidget has no limit on the number of files which may be uploaded;

#### Potential point of failure
WComponents will attempt to process all uploaded files according to the action determined within the application but will take steps to preserve the memory and stability of the application server. Therefore if a WMultiFileWidget is allowed to upload an unlimited number of files some files may not be processed depending upon the size and number of files uploaded.

### The useThumbnails property

This is a Boolean property which if set `true` indicates that uploaded files should display a thumbnail pertinent to the uploaded file. Otherwise uploaded files (in a WMultiFileWidget) will display the file name as a link.

### The thumbnailSize property

This property is a Dimension which provides the size of thumbnail if the `useThumbnails` property is `true`.

### The dropzone property

This property applies to WMultiFileWidget. It is used to set a dropzone for uploading files to the `id` property of another WComponent in the current view. If it is not set the WMultiFileWidget is its own dropzone.

### The disabled property

A WFileWidget may be disabled on page load. When disabled the WFileWidget will not respond to user input or interaction.

This property may be used in conjunction with [[WSubordinateControl]] to enable or disable content without making another server call.

### The hidden property

A WFileWidget may be hidden on page load. When hidden the WFileWidget is not available to any compliant user agent. It is present in the source and is not obscured in any way. This property is determined by a [[WSubordinateControl]]. When a WFileWidget is hidden a [[WLabel]] associated with it is also hidden.

### The readOnly property

The `readOnly` property changes the output rendering of the WFileWidget so that it displays any uploaded file(s) but does not allow for addition, removal or update of these.

A WFileWidget in a `readOnly` state may be the target of a [[WSubordinateControl]] or [[WAjaxControl]]. If it is the target of an AJAX action its state may be changed to remove the `readOnly` setting.

### The toolTip property

See [[toolTip|WComponents toolTip property]]. This property may be used to create an accessible label equivalent for the component if the application design precludes the presentation of a visible label.

### The required property

This property marks a WFileWidget as being a mandatory field in the UI. The [[WLabel]] for the component is also decorated with a visual indicator that the component is mandatory.

## Access Keys

A [[WLabel]] for a WFileWidget may be given an [[access key|Using Access Keys]] to provide rapid keyboard access. Using the access key to access a WFileWidget will immediately activate the file upload dialog in most modern user agents.

## Dropping files to upload

WMultiFileWidget allows files to be uploaded when they are dropped onto the component's dropzone. The default dropzone is the component itself. This is not available to keyboard users but it does not remove the normal multi-file upload capability of the browser which is keyboard drivable. It does not, therefore, contravene our accessibility standards.

## Related components

* [[WComponent form controls]]

## Further information

* [JavaDoc for WFileWidget](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WFileWidget.html);
* [JavaDoc for WMultiFileWidget](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WMultiFileWidget.html);
* [SchemaDoc](http://bordertech.github.io/wcomponents/schema/fileUpload_xsd.html);
* [HTML Specification](https://html.spec.whatwg.org/multipage/forms.html#the-input-element);
* [[List of WComponents]].
