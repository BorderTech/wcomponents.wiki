TLDR? [[Theme creation step by step]] gives a quick overview of creating a simple theme but you _will_ want to come back here.

A WComponents theme should extend the default `wcomponents-theme`. A theme may also extend another theme which itself extends `wcomponents-theme`.

It is possible to create a complete theme from scratch (which does not extend `wcomponents-theme`) but that is not recommended.

The WComponents themes represent the client layer. The theme for a web application will consist of XSLT, JavaScript, Sass, XML and images required to represent the application's user interface in a browser. The rest of this document assumes one is themeing a web application (otherwise don't use WComponents). The intention of the implementation mechanism is to allow customization of `wcomponents-theme`. A typical reason to do this is to change the default banner, the colors, icons, images etc. Other reasons may be to make the scripts smaller by excluding functionality you do not need or to add support for browsers not catered for by WComponents out of the box.

Customizations are achieved by:

* excluding resources from `wcomponents-theme`
* adding additional resources not present in `wcomponents-theme`
* overriding resources and properties in `wcomponents-theme`

An implementation is created simply by mirroring the directory structure of the common theme source code, a picture tells a thousand words, see below. NOTE: you may choose to mirror all of the directories but you only _need_ to create those you will use.

```
myimplementation <-- THE NAME OF THE IMPLEMENTATION
|-- POM.xml
|-- sources.xml <-- IF you need to have Maven create a sources zip.
|-- excludes.txt <-- MANDATORY but may be an empty file.
|-- inherit.txt <-- ONLY if your implementation inherits from an implementation other than 'default'.
|-- plugins.include.txt <-- ONLY if your implementation uses one or more of the 'plugin' components.
'-- src
 |-- main
 |   |-- i18n
 |   |-- images
 |   |-- js
 |   |-- plugins
 |   |   `-- plugin_name <-- top level plugin directory any subdirectory may be omitted if not required.
 |   |       |-- i18n
 |   |       |-- js
 |   |       |-- properties
 |   |       |-- sass
 |   |       |-- xml
 |   |       '-- xslt
 |   |-- properties
 |   |-- sass
 |   |-- xml
 |   '-- xslt
 |
 '-- test
     '-- intern
         '-- resources
```

 Source code in `wcomponents-theme` directory will be built into each implementation. One could, for example, create an
 implementation out of nothing but empty directories and you will end up with a theme that is exactly the same as the
 default build with no customisation at all (but don't).

 Source code in the `myimplementation` directory will be integrated with the common code for your implementation.

## Edit the excludes file (if required)

The excludes file (excludes.txt) is created in the implementation root directory by the Ant script build-implementation.xml. If you have created the implementation tree manually you should create this file even if you will not be using any excludes.

The excludes file contains a list of files to exclude with wildcards. If you are excluding complete UI components the filenames for these should be included in the excludes file with appropriate modifications.

Resources are not excluded from the implementation itself, they only apply to the resources which the implementation inherits.

One does not need to exclude JavaScript files. The JavaScript is included only if necessary.

### Example:

To exclude all tabsets the excludes file entry would be: **wc.ui.tabset.**. This will exclude wc.ui.tabset.scss (and wc.ui.tabset.\*.scss, wc.ui.tabset.xsl and wc.ui.tabset.properties.

If your implementation is for an application which is to be served over slow connections we recommend all UI controls which will not be used in the application be excluded. This will reduce the size of the JavaScript, Sass and XSLT loaded and improve performance, especially in Internet Explorer.

### Special exclude conditions for XSLT

It is perfectly valid to exclude XSLT using this mechanism. Excluding a component does not prevent the application developer using that component, it will simply stop the component from working. It is possible therefore to have a component which does not transform. This can cause significant problems. We recommend for components which are to be excluded that in addition to listing them in the excludes file that a transform in the `wc` namespace be created in the implementation which transforms the component to nothing.

In the case of tabset (see example above) this transform would be the file `wc.ui.tabset.xsl` and the required template would be:
``` xml
<xsl:template match="ui:tabset"/>
```

## File naming

Your implementation will probably consist of a number of files which add to or replace source files in the core. A source file with the same name as a file in `wcomponents-theme` will replace that file, otherwise your source will be added to the `wcomponents-theme` source in such a way as will cause over-rides where necessary.

The files in your theme implementation must use the appropriate file extension to be included in the build. These extensions are:

* Javascript: .js
* Sass: .scss
* XML: .xml
* XSLT: .xsl

**NOTE:** There are a set of special naming rules for Sass that should only load in specific browsers/platforms. See the README.md in the Sass directory for more information.

 We **strongly recommend** the following naming convention for files which are adding to the common source:

* Take a shortened (1-6 character) representation of the implementation name;
* Add a period and the appropriate name space (.ui for UI controls for example);
* add a period and the WComponent component name (without the W) or XML element name (excluding the XML namespace of ui:) (.selectToggle for example); and
* add the appropriate file extension.

### Example: naming an implementation over-ride file for WSelectToggle

WSelectToggle is a WComponent which produces  user interface controls. Its XML output is an element name `<ui:selectToggle\>`. The common files associated with this component are wc.ui.selectToggle.*

If we have a implementation named "corporate look" we may decide to use a file prefix of 'corp'. Then our override files for WSelectToggle's theme may be:
* corp.ui.selectToggle.css
* corp.ui.selectToggle.xsl

## Inheriting from Another Implementation

It is possible to "subclass" an implementation. To do this include a text file in the implementation root directory (same level as the excludes.txt file).

The file must be called **inherit.txt** and must contain the `PATH` of the implementation to inherit from.

## Making your theme changes

### Changing theme colors

The easiest first step in creating a look and feel theme is to change the colors. All colors in the application are
determined by the Sass variables in `vars_colorscheme.scss`. You can also update the colorscheme component mepping in `vars_colors.scss`.

### Changing and adding graphics

The default theme in `wcomponents-theme` includes some inbuilt iconography. Much of this is from the [Open Icon Library](http://sourceforge.net/projects/openiconlibrary/). These images are 16px x 16px and can be easily swapped out by placing an image with the same file name in your implementation.

Other images should be added to your implementation's `images` directory and added to Sass as required.

### Changing and adding Sass

The Sass is modular based on the UI components. There is also generic Sass in wc.common.\*.scss.

Overriding or adding to the Sass is undertaken in the common way: a file with the same name as a common file will replace that common file, a file with a different name will add. When the Sass is built the implementation specific Sass is appended to the file created from the concatenation of the `wcomponents-theme` Sass. This allows the use of selectors with the same specificity in an implementation to override `wcomponents-theme` selectors.

### Changing the HTML output

WComponents produce XML which is then transformed to HTML using XSLT. The common XSLT outputs HTML5.

All XSLT changes should be made within the implementation directory structure. The usual naming convention operates: to
override a common file use the same name, to add to it use a different name. Most XSLT files contain only a single
template (match or named) which makes overriding as simple as creating a new file with the same name.

#### The XSLT build process

The XSLT is built in two stages. First the files are concatenated with property replacement to an intermediate XML
file. This file is then transformed to a final XSLT file. This allows us to have XSLT complete source files which help
with code completion and debugging in development and define all elements in a way which will not cause output issues
in some browsers but still output a tight well formed XSLT at the end. The intermediate transform is undertaken by
`build_all.xsl` and requires an XSLT2 capable transform engine.

#### Overriding a complete XSLT file

If you create an implementation file with the same name as a `wcomponents-theme` file you to completely replace a component. It is recommended that, should you do this, you should start by copying the `wcomponents-theme` file to your implementation then change it. The `wcomponents-theme` files should contain enough information to allow them to be changed by any moderately competent XSLT developer.

#### Overriding a template within a file

A very small number of XSLT files contain a number of templates. These should not usually need to be changed. If you do
need to change one (or more) of these templates without changing or copying the whole file you should start by making
a new XSLT file with the implementation prefix and copying the template(s) to be changed into that file.

Make your changes then give the new template a priority of greater than 1, we use priorities in steps of 5 which is way
more than a normal match with predicate selector priority. The intermediate transform will collect all templates with
the same name, same match and mode, or same match with no mode and only copy the one with the highest priority to the
output XSLT, this XSLT to XSLT transform will also remove the priority attribute so it is safe to use it on named
templates which would otherwise not conform with the specification.

#### Adding new transforms

To add new templates simply create a new XSLT file for each template in the implementation and name it with the
implementation prefix. We recommend making the file a stand-alone valid XSLT file to make your life easier but the
intermediate transform does not require this.

### XSLT of excluded components

Excluding a component in an implementation does not prevent that component being used within the Java layer. Therefore
we **strongly** recommend that any complete component which is to be excluded should have its default template replaced
with a null template.

To remove WSelectToggle for example your theme should contain a file wc.ui.selectToggle.xsl which contains a null template for ui:selectToggle such as:
``` xml
<xsl:template match="ui:selectToggle"/>
```

The XSLT for a given component may include many templates for included descendant elements (such as the ui:tr descendants of a ui:table) or named templates. If the template for the components outer element is made a null template then the other template files can safely be excluded or replaced with **empty** files of the same name (not null templates). This will make for a smaller and more efficient transform being delivered to the client. To exclude all tabsets (for example) it is sufficient to have a null transform for ui:tabset and exclude all other tabset, tabGroup and tab transform files (including the named templates for those particular components).

XSLT which is reused by a number of components are named wc.common.\*.xsl. If a named template is called from more than
one component it will be in a common file. This allows a component to be excluded without excluding a named template
which may be used by another component.

For example, the named template selectToggle is used by ui:selectToggle and by ui:table to build select all/none controls. The consequence of moving the named template to a common file is that one can safely exclude either WTable or WSelectToggle without removing the named template which is common to both. The XSLT compressor will attempt to remove any named templates which are not used.

### Changing the JavaScript

To override a script file make a new file with the same name as a common file. To add extensions make files with new
file names. The code standards, conventions and requirements are complex and outlined separately from this document as
it goes beyond themeing into component development.


## Including and excluding components

Each UI control consists of XSLT, JavaScript and Sass. The XSLT and Sass are included by default and if never required
may be added to the excludes.txt file. The JavaScript is only included if required.

### Requiring JavaScript

The XSLT sets up the JavaScript requires for every available component. This is done in the following XSLT files:

<dl>
<dt>wc.common.registrationScripts.xsl</dt>
<dd>This file sets up the registration and require processes. It should rarely need to be changed or overridden. The
	rest of these XSLT files are subsctions of this.</dd>

<dt>wc.common.registrationScripts.coreRegistrationScripts.xsl</dt>
<dd>This file tests for all components which require some form of registration for functionality. It does this by using
	a descendant XPath query. If a particular component is never required in a theme this file may be overridden and
	replaced with one which does not include a search for that file. In general these descendant selectors, whilst slow
	in XSLT terms, are not a significant burden in real time and so this file is usually left as-is. This file contains
	one subsection.</dd>

<dt>wc.common.registrationScripts.localRegistrationScripts.xsl</dt>
<dd>This file provides a null template by default. It is designed to make it easier to add registration for theme
	specific components as it means one does not have to override the entire
	wc.common.registrationScripts.coreRegistrationScripts.xsl merely to add new components.</dd>

<dt>wc.common.registrationScripts.requiredLibraries.xsl</dt>
<dd>This file provides all requirejs 'requires' for all components. It also uses descendant XPath queries and may be
	overridden. If the theme includes JavaScript in the file wc/common.js then the requires for the same
	JavaScript in this XSLT should be removed to improve load-time efficiency. It contains several sub-sections.</dd>

<dt>wc.common.registrationScripts.commonRequiredLibraries.xsl</dt>
<dd>This file provides requires for components which are commonly found in many views in typical applications. In many
	cases these would be included in wc/common.js and this file be replaced with a null template. If the theme does not
	use this file and overrides wc.common.registrationScripts.requiredLibraries.xsl then the call to this template may
	be omitted and the file name added to the excludes.txt. This will reduce the overall size of the XSLT and make a
	tiny improvement in processing speed.</dd>

<dt>wc.common.registrationScripts.localRequiredLibraries.xsl</dt>
<dd>This file provides a null template by default. It is designed to allow a theme to add new requires without making
	substantial changes to its inherited wc.common.registrationScripts.requiredLibraries.xsl. If the theme does not use
	this file and overrides wc.common.registrationScripts.requiredLibraries.xsl then the call to this template may be
	omitted and the file itself be added to the excludes.txt. This will reduce the overall size of the XSLT and make a
	tiny improvement in processing speed.</dd>

<dt>wc.common.registrationScripts.impl_registration.xsl</dt>
<dd>This file provides a null template by default. It allows for complete registration and require processing at the
	theme level. It is most commonly used to include the root XSLT named template for each required plugin.</dd>
</dl>

### Including Sass

All core Sass for all components is included by default. Sass for particular browsers and platforms is included as
required from the script wc/style/loader.js. To add new Sass or override existing files the Sass source files are simply
added to the Sass directory in the theme. Using the same file name as the default file will override that entire file,
adding a file with a different name will add the Sass.

There are three ways to include platform and browser specific CSS:

1. create a Sass file with the name \*.pattern_[TEST].scss where TEST is a simple hasjs test supported by dojo/sniff (for example use pattern_ff for Firefox which is tested using `has("ff")`);
2. create a Sass file `\*.ie[0-9]{1,2}.scss` to include CSS for Internet Explorer based on its version;
3. create any Sass file convention with a final name segment `.patten_[SOMETHING].scss` and override the XSLT template `wc.ui.root.n.styleLoaderConfig.xsl` to create a custom configuration for wc/loader/style.js. The format of the configuration file is explained at length in the JSDoc for module wc/style/loader.js and the format for including custom Sass is explained in the XSLT file.

#### Excluding a component's CSS

If a particular component is never required its CSS may be excluded by adding it to the excludes.txt file. All Sass files particular to a specified component should be excluded. This will make the Sass output files smaller and improve performance. This is particularly important for applications which target mobile users.

### Including XSLT

All XSLT for all components is included by default. To add XSLT for a new component its file(s) is/are included in the XSLT directory of the theme.

### Excluding XSLT

There are two options for excluding XSLT. Using the normal process of using excludes.txt  by adding the component's XSLT file name(s). All helper templates and explicit descendant element templates should also be excluded but may be excluded by the XSLT compressor if they are unused.

A preferred method for excluding a component's XSLT is by creating a masking template. Excluding a component's XSLT from a theme does not prevent a Java application developer from using that component but will result in the XML being copied to the output stream rather than being transformed.  In this scenario helper templates and distinct sub element templates are added to the excludes.txt file but the top level element of the component is not excluded; instead the template for the component is overridden with a template which provides no output.

## Further information

* [[Theme creation step by step]] gives a quick overview of creating a simple theme;
* [[Building]] for beginners;
* [[Debugging a theme]];
* [[Theme server config]];
* [[Accessibility]];
* [[Internationalisation|Theme i18n]];
* [[Adding custom CSS]];
* [[Adding custom JavaScript]].
