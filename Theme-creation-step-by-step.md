The purpose of this document is to give you a few quick steps to get you up and running with a custom theme for a corporate WComponents application. More details about creating a theme can be found in [[Creating a theme]].

<!-- TOC depthFrom:2 depthTo:4 withLinks:1 updateOnSave:0 orderedList:0 -->

- [Set up the file system for your implementation](#set-up-the-file-system-for-your-implementation)
- [Changing the look: Common Sass overrides](#changing-the-look-common-sass-overrides)
	- [Sass variables](#sass-variables)
	- [Page banner and Footer](#page-banner-and-footer)
	- [Page structure and common elements](#page-structure-and-common-elements)
- [Excluding components to improve performance](#excluding-components-to-improve-performance)
- [Conclusion](#conclusion)
- [Further information](#further-information)

<!-- /TOC -->

## Set up the file system for your implementation

Even if you have a relatively simple implementation you should set up a complete implementation directory tree and place your implementation files in this tree. You should **never** change the core WComponents theme files unless you are contributing to the core WComponents development.

For more information about the structure of an implementation see [[Creating a theme]].

## Changing the look: Common Sass overrides

If making changes to the common Sass variables makes a 95% complete implementation a few simple changes to some Sass make the other 5%.

### Sass variables

Sass variables are obtained from file `/sass/_vars.scss` (`/sass/var/*` from v1.4). There are two main variable files in v1.3-: `_common.scss` for most vars and `_colours.scss` for colour definitions. There is also an empty overrideable stub file `_implementation_vars.scss`. All overrideable vars are marked `!default` and the easiest way to over-ride specific vars is to create a theme specific `_implementation_vars.scss` containing the overrides.

From v1.4 the vars have been restructured in to a folder of smaller files but the `_implementation_vars.scss` has been left in the Sass source root for ease of override.

### Page banner and Footer

It is usual (and recommended) that the page header be created using a [[WPanel]] of `Type.HEADER`. This [[WPanel]] gets the landmark role of "banner" and is styled in `/sass/wc.ui.panel.header.scss` (`/sass/_wc.panel.header` from v1.4 onwards). You may want to add to or override the header Sass which is a stub. As usual the image and replacement/additional Sass should be added to the implementation source tree rather than changing the core files.

The page footer (if used) should be implemented using a [[WPanel]] of `Type.FOOTER`. This will output a HTML 5 FOOTER element.

### Page structure and common elements

The Sass file `wc.common.page[.*].scss` contains a set of commonly used definitions for the body element, common HTML elements (such as `p` and `a`) and utility classes. This is a relatively small CSS and is easy to override completely, though you may wish to keep what is there and add any necessary overrides.

This file also has rules for hidden and off-screen elements. There is a significant difference between an element which is hidden (using the hidden attribute) and an element which is moved out of the viewport. You must maintain this difference (which is determined in the XSLT and manipulated in JavaScript) to maintain WCAG 2.0 compliance.

## Excluding components to improve performance

The theme excludes file can be used to remove complete components from the theme. This will reduce the quantity of CSS travelling over the network when an application is first used. This can improve initial page loading and all page rendering.

The excludes file and its usage is explained in brief in [[Creating a theme]].

## Conclusion

Sass overrides described above are generally sufficient to get a WComponents application up and running in a simple corporate look. The more complex the eye-candy of your interface the more Sass (and images) you will have to add.

## Further information

- [[Creating a theme]] gives a detailed overview of creating a theme.
- How to [[build|Building]] the theme and set build options.
- [[Debugging a theme]] gives information on setting up a front-end JavaScript/CSS debugging environment.
- [[Theme testing]] details how to run JavaScript tests.
- [[Theme server config]] gives information on configuring your web server for correct delivery of theme assets.
- [[Accessibility]] is a fundamental aspect of WComponents themes.
