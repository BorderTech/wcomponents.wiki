The purpose of this document is to give you a few quick steps to get you up and running with a custom theme for a corporate WComponents application. More details about creating a theme can be found in [[Creating a theme]].

<!-- TOC depthFrom:2 depthTo:3 withLinks:1 updateOnSave:0 orderedList:0 -->

- [Set up the file system for your implementation](#set-up-the-file-system-for-your-implementation)
- [Changing the view: Common Sass and image overrides](#changing-the-view-common-sass-and-image-overrides)
	- [Page banner and Footer](#page-banner-and-footer)
	- [Page structure and common elements](#page-structure-and-common-elements)
	- [Headings](#headings)
	- [Other common HTML elements CSS](#other-common-html-elements-css)
- [Excluding components to improve performance](#excluding-components-to-improve-performance)
- [Conclusion](#conclusion)
- [Further information](#further-information)

<!-- /TOC -->

## Set up the file system for your implementation

Even if you have a relatively simple implementation you should set up a complete implementation directory tree and place your implementation files in this tree. You should **never** change the core WComponents theme files unless you are contributing to the core WComponents development.

For more information about the structure of an implementation see [[Creating a theme]].

## Changing the view: Common Sass and image overrides

If making changes to the common Sass color variables makes a 95% complete implementation a few simple changes to some images
and Sass make the other 5%.

### Page banner and Footer

It is usual (and recommended) that the page header be created using a WPanel of Type.HEADER. This WPanel gets the landmark role of "banner" and is styled in `/sass/wc.ui.panel.header.scss`. You may want to add to or override the header CSS which is a stub. As usual the image and replacement/additional Sass should be added to the implementation source tree rather than changing the core files.

The page footer (if used) should be implemented using a WPanel of Type.FOOTER. This will output a HTML 5 FOOTER element.
This element is styled in `wc.ui.panel.footer.scss` which is a stub.

### Page structure and common elements

The Sass file `wc.common.page[.*].scss` contains a set of commonly used definitions for the body element, common HTML elements (such as P and A) and some fixes for common non-conformance. This is a relatively small CSS and is easy to override completely, though you may wish to keep what is there and add any necessary overrides.

This file also has rules for hidden and off-screen elements. There is a significant difference between an element which is hidden (using the hidden attribute) and an element which is moved out of the viewport. You must maintain this difference (which is determined in the XSLT and manipulated in JavaScript) to maintain WCAG 2.0 compliance.

### Headings

The heading Sass for is in `wc.ui.heading.scss` which is a stub file for ease of over-ride.

### Other common HTML elements CSS

Any file with a name which starts `wc.common` relates to the output of more than one WComponent, and may relate to the
output of many disparate WComponents. An example of this which you may want to adapt is `wc.common.list[.*].css` which
defines several common aspects of the UL, OL and LI elements which are output by a number of components, including
complex data input controls.

## Excluding components to improve performance

The theme excludes file can be used to remove complete components from the theme. This will reduce the quantity of XSLT and CSS travelling over the network when an application is first used. This can improve initial page loading and all page rendering, especially in IE8 and 9 which have particularly poor XSLT processors and CSS engines.

The excludes file and its usage is explained in brief in [[Creating a theme]].

## Conclusion

Sass and image overrides described above are generally sufficient to get a WComponents application up and running in a simple corporate look. The more complex the eye-candy of your interface the more Sass and images you will have to add.


## Further information

* [[Creating a theme]] gives a detailed overview of creating a theme.
* How to [[build|Building]] the theme and set build options.
* [[Debugging a theme]] gives information on setting up a front-end JavaScript/CSS debugging environment.
* [[Theme server config]] gives information on configuring your web server for correct delivery of theme assets.
* [[Accessibility]] is a fundamental aspect of WComponents themes.
