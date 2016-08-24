**WFileWidget** is a component for creating file upload fields. **WMultiFileWidget** is a component for creating a multi file upload tool and their associated file management list. All of this documentation applies to both except where explicitly stated otherwise.

<!-- TOC depthFrom:2 depthTo:4 withLinks:1 updateOnSave:0 orderedList:0 -->

- [WMultiFileWidget](#wmultifilewidget)
	- [Advantages of WMultiFileWidget](#advantages-of-wmultifilewidget)
- [Labeling a file upload](#labeling-a-file-upload)
- [Appearance](#appearance)
- [HTML output](#html-output)
	- [Read only mode](#read-only-mode)
- [UI Properties](#ui-properties)
	- [The acceptedMimeTypes property](#the-acceptedmimetypes-property)
	- [The maxFileSize property](#the-maxfilesize-property)
	- [The maxFiles property](#the-maxfiles-property)
		- [Potential point of failure](#potential-point-of-failure)
	- [The columns property](#the-columns-property)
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

## WMultiFileWidget
Under most circumstances WMultiFileWidget should be preferred to WFileWidget, even if the upload is to be [limited](#the-maxfiles-property) to a single file. WMultiFileWidget provides for asynchronous and drag-and-drop upload including setting a [custom dropzone](#the-dropzone-property) for the upload action.

### Advantages of WMultiFileWidget
* asynchronous upload;
* support for drag and drop upload;
* display of uploaded file's filename and/or icon;
* optional pre-upload image editor to do simple resizing, cropping, rotation and zoom of the image including customisable masks.

## Accessibility
All file upload components must be adequately labelled (see below).

WMultiFileWidget allows files to be uploaded when they are dropped onto the component's dropzone. The default dropzone is the component itself. This is _not available_ to keyboard-only users but it does not remove or replace the normal multi-file upload capability of the browser which is keyboard drivable. It does not, therefore, contravene accessibility norms.

### Labeling a file upload
All WFileWidgets and WMultiFileWidgets in a UI must be associated with a label or otherwise have their usage and intent exposed to all users. This may be done using (in order of preference):

* [[WLabel]] or by using the component in a [[WFieldLayout]] (preferred) this is _required_ if the label must be visible in the UI; or
* using the [[toolTip|WComponents toolTip property]] property if the label does not have to be visible in the UI; or
* using the [[accessibleText|WComponents accessibleText property]] property.

When designing a UI containing a file upload component and a visible label the [[WLabel]] **must** be placed immediately **before** the file upload component. This is done automatically by [[WFieldLayout]].

## Appearance
WFileWidget and WMultiFileWidget, when presented as an editable control with no files present, are identical:
* ![File upload with no file present](img/WFileWidget.png)

When a file is added to the control WFileWidget simply shows the file name in the input field whereas WMultiFileWidget provides the file name or thumbnail with a link and delete control:

* WFileWidget

  ![WFileWidget with a file ready to upload](img/WFileWidget-filled.png)
* WMultiFileWidget

  ![WMultiFileWidget with a file ready to upload](img/WMultiFileWidget-filled.png)
* WMultiFileWidget with thumbnails

  ![WMultiFileWidget with two files showing thumbnails](img/WMultiFileWidget-thumbs.png)

The presentation of the file list or thumbnails of WMultiFileWidget are determined by the [columns property](#the-columns-property).
* No columns set

  ![WMultiFileWidget with columns unsset](img/WMultiFileWidget-column.png)
* Three columns set

  ![WMultiFileWidget with columns set to 3](img/WMultiFileWidget-columns.png)
* Columns set explicitly to 0

  ![WMultiFileWidget with columns set to 0](img/WMultiFileWidget-row.png)

When [read-only](#the-readonly-property) WMultiFileWidget shows uploaded files (optionally as thumbnails) but without the upload and delete controls:
* ![WMultiFileWidget in read-only mode](img/WMultiFileWidget-column-ro.png)
* ![WMultiFileWidget in read-only mode](img/WMultiFileWidget-columns-ro.png)
* ![WMultiFileWidget in read-only mode](img/WMultiFileWidget-row-ro.png)

## HTML output
WFileWidget outputs a HTML input element of type="file".

WMultiFileWidget outputs a HTML fieldset element containing form-related interactive content and must not be used in any context which [[forbids this content category|WComponent content models#components-which-must-not-include-interactive-controls]].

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

### The columns property
This property applies only to WMultiFileWidget. It determined the arrangement of uploaded files. The value indicates the number of columns into which the files are arranged. If it is not set then the files are output in a single column. If set to 0 then the files are output in a row.

### The useThumbnails property
This property applies only to WMultiFileWidget. This is a Boolean property which if set `true` indicates that uploaded files should display a thumbnail pertinent to the uploaded file. Otherwise uploaded files will display the file name as a link.

### The thumbnailSize property
This property applies only to WMultiFileWidget. This property is a Dimension which provides the size of thumbnail if the `useThumbnails` property is `true`.

### The dropzone property
This property applies only to WMultiFileWidget. It is used to set a dropzone for uploading files to the `id` property of another WComponent in the current view. If it is not set the WMultiFileWidget is its own dropzone.

### The disabled property
A WFileWidget or WMultiFileWidget may be disabled on page load. When disabled the component will not respond to user input or interaction. This property may be used in conjunction with [[WSubordinateControl]] to enable or disable content without making another server call.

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

## Related components
* [[WComponent form controls]]

## Further information
* [JavaDoc for WFileWidget](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WFileWidget.html);
* [JavaDoc for WMultiFileWidget](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WMultiFileWidget.html);
* [SchemaDoc](http://bordertech.github.io/wcomponents/schema/fileUpload_xsd.html);
* [HTML Specification](https://html.spec.whatwg.org/multipage/forms.html#the-input-element);
* [[List of WComponents]].
