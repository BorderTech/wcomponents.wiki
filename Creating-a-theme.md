TLDR? [[Theme creation step by step]] gives a quick overview of creating a simple theme but you _will_ want to come back here.

- [Introduction](#introduction)
  - [The POM](#the-pom)
- [Edit the excludes file (if required)](#edit-the-excludes-file-if-required)
  - [Example](#example)
- [File naming](#file-naming)
  - [Example](#example)
- [Inheriting from another Implementation](#inheriting-from-another-implementation)
- [Making your theme changes](#making-your-theme-changes)
  - [Changing theme colors](#changing-theme-colors)
  - [Changing and adding graphics](#changing-and-adding-graphics)
  - [Changing and adding Sass](#changing-and-adding-sass)
  - [Changing the JavaScript](#changing-the-javascript)
- [Including and excluding components](#including-and-excluding-components)
  - [Requiring JavaScript](#requiring-javascript)
  - [Including Sass](#including-sass)
  - [Excluding Sass](#excluding-sass)
- [Further information](#further-information)

## Introduction

A WComponents theme should extend the default `wcomponents-theme`. A theme may also extend another theme which itself extends `wcomponents-theme`. It is _possible_ to create a complete theme from scratch (which does not extend `wcomponents-theme`) but that is not recommended.

The WComponents themes represent the client layer. The theme for a web application will consist of JavaScript, Sass, XML, HTML and images required to represent the application's user interface in a browser. The intention of the implementation mechanism is to allow customization of `wcomponents-theme`. A typical reason to do this is to change the default banner, the colors, icons, images etc. Other reasons may be to make the scripts smaller by excluding functionality you do not need or to add support for browsers not catered for by WComponents out of the box.

Customizations are achieved by:

- excluding resources from `wcomponents-theme`
- adding additional resources not present in `wcomponents-theme`
- overriding resources in `wcomponents-theme`

An implementation is created simply by mirroring the directory structure of the common theme source code, a picture tells a thousand words, see below. NOTE: you may choose to mirror all of the directories but you only _need_ to create those you will use.

```
myimplementation <-- THE NAME OF THE IMPLEMENTATION
|-- POM.xml
|-- sources.xml <-- IF you need to have Maven create a sources zip.
|-- excludes.txt <-- MANDATORY but may be an empty file.
|-- inherit.txt <-- ONLY if your implementation inherits from an implementation other than 'default'.
'-- src
  |-- main
  |   |-- images
  |   |-- js
  |   |-- resource
  |   '-- sass
  |
  '-- test
    '-- intern
      '-- resources
```

Source code in `wcomponents-theme` will be built into each implementation. One could, for example, create an implementation out of nothing but empty directories and you will end up with a theme that is exactly the same as the default build with no customisation at all.

Source code in the `myimplementation` directory will be integrated with the common code for your implementation. In the case of Sass/CSS where source order may be important the implementation CSS is appended to the default CSS so any rule with a selector of equal precedence in an implementation will override default.

A sample set of them commands to get started is shown below.

``` csh
mkdir my-theme
cd my-theme
git init
touch README.md
touch POM.xml
touch excludes.txt
mkdir -p src/main/sass
touch src/main/sass/_implementation_vars.scss
```

### The POM

WComponents themes currently build using Maven. Therefore they need a POM. Note though that the POM refers to the wcomponent-theme-parent as the current project's parent and the WComponents version used to create your theme must be added twice: once in the parent section as the parent version and once as a property which is then used during the rest fo the build cycle. This is unfortunate but, as usual, we can blame maven.

The following is a sample POM for the theme created using the commands above.

``` xml
<project xmlns="http://maven.apache.org/POM/4.0.0" 
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>

  <parent>
    <groupId>com.github.bordertech.wcomponents</groupId>
    <artifactId>wcomponents-theme-parent</artifactId>
    <!-- 
      Manually change this to the desired version of WComponents AND 
      change it in wc.project.version below. 
    -->
    <version>1.4.20</version>
  </parent>

  <properties>
    <!--
      Manually keep this in sync with the WComponents version we
      inherit from above.
    -->
    <wc.project.version>1.4.20</wc.project.version>
    <theme.dir>${basedir}${file.separator}..</theme.dir>
    <theme.impl.dir>${theme.dir}</theme.impl.dir>
    <theme.core.dir>${theme.unpack.dir}${file.separator}${theme.default.name}</theme.core.dir>
    <theme.impl.name>${project.artifactId}</theme.impl.name>
    <theme.skip.antrun>false</theme.skip.antrun>
    <theme.skip.unpack>false</theme.skip.unpack>
  </properties>

  <version>1.0.0-SNAPSHOT</version>
  <groupId>wcomponent</groupId>
  <!--
    The artifactId must (currently) be the same as the project
    directory name due to a flaw in the build mechanism.
  -->
  <artifactId>my-theme</artifactId>
  <packaging>pom</packaging>
</project>
```

## Edit the excludes file (if required)

The excludes file (excludes.txt) is created in the implementation root directory by the Ant script build-implementation.xml. If you have created the implementation tree manually you should create this file even if you will not be using any excludes.

The excludes file contains a list of files to exclude with wildcards. If you are excluding complete UI components the filenames for these should be included in the excludes file with appropriate modifications.

Resources are not excluded from the implementation itself, they only apply to the resources which the implementation inherits.

One does not need to exclude JavaScript files. The JavaScript is included only if necessary.

### Example

To exclude all tabsets the excludes file entry would be: **wc.ui.tabset.**. This will exclude `wc.ui.tabset.scss` (and `wc.ui.tabset.\*.scss`). This is being made easier by using Sass partials for as much of the non-component base Sass as possible.

If your implementation is for an application which is to be served over slow connections we recommend all UI controls which will not be used in the application be excluded. This will reduce the size of the JavaScript and CSS loaded and improve performance, especially in Internet Explorer.

## File naming

Your implementation will probably consist of a number of files which add to or replace source files in the core. A source file with the same name as a file in `wcomponents-theme` will replace that file, otherwise your source will be added to the `wcomponents-theme` source in such a way as will cause over-rides where necessary.

The files in your theme implementation must use the appropriate file extension to be included in the build. These extensions are:

- Javascript: .js
- Sass: .scss

**NOTE:** There are a set of special naming rules for Sass that should only load in specific browsers/platforms. See the README.md in the Sass directory for more information. We **strongly recommend** the following naming convention for files which are adding to the common source:

- Take a shortened (1-6 character) representation of the implementation name;
- Add a period and the appropriate name space (.ui for UI controls for example);
- add a period and the WComponent component name (without the W) or XML element name (excluding the XML namespace of ui:) (.selectToggle for example); and
- add the appropriate file extension.

### Example

Let us take a look at naming an implementation over-ride file for WSelectToggle. WSelectToggle is a WComponent which produces user interface controls. Its XML output is an element name `ui:selecttoggle`. The common files associated with this component are `wc.ui.selectToggle.*`.

If we have a implementation named "corporate" we may decide to use a file prefix of 'corp'. Then our override files for WSelectToggle's theme _may_ be:
- corp.ui.selectToggle.css
- corp.ui.selectToggle.xsl

## Inheriting from another Implementation

It is possible to "subclass" an implementation. To do this include a text file in the implementation root directory (same level as the excludes.txt file).

The file must be called **inherit.txt** and must contain the `PATH` of the implementation to inherit from.

## Making your theme changes

### Changing theme colors

The easiest first step in creating a look and feel theme is to change the colors. All colors in the application are
determined by the Sass variables in `vars_colorscheme.scss`. You can also update the colorscheme component mepping in `vars_colors.scss`.

### Changing and adding graphics

The default theme in `wcomponents-theme` includes very few images and inbuilt iconography is done using [Font Awesome]. Other images should be added to your implementation's `images` directory and added to Sass as required.

### Changing and adding Sass

The Sass is modular based on the UI components. There is also generic Sass in `wc.common.*.scss`.

Overriding or adding to the Sass is undertaken in the common way: a file with the same name as a common file will replace that common file, a file with a different name will add. When the Sass is built the implementation specific Sass is appended to the file created from the concatenation of the `wcomponents-theme` Sass. This allows the use of selectors with the same specificity in an implementation to override `wcomponents-theme` selectors.

### Changing the JavaScript

To override a script file make a new file with the same name as a common file. To add extensions make files with new file names. The code standards, conventions and requirements are complex and outlined separately from this document as it goes beyond themeing into component development.

## Including and excluding components

Each UI control consists of XSLT, JavaScript and Sass. The XSLT is never sent to the client but processed in Java, the Sass is included by default and if never required may be added to the excludes.txt file. The JavaScript is only included if required.

### Requiring JavaScript

The XSLT sets up the JavaScript requires for every component in the output XML. This may be short-cut by adding commonly used UI controls to a theme's `wc/common.js` file.

### Including Sass

All core Sass for all components is included by default. Sass for particular browsers and platforms is included as required from the script `wc/style/loader.js`. To add new Sass or override existing files the Sass source files are simply added to the Sass directory in the theme. Using the same file name as the default file will override that entire file, adding a file with a different name will add the Sass.

There are three ways to include platform and browser specific CSS:

1. create a Sass file with the name `*.pattern_[TEST].scss` where `TEST` is a simple `hasjs` test supported by `dojo/sniff` or added to the theme's `compat/compat.js` tests (for example use `pattern_ff` for Firefox which is tested using `has("ff")`);
2. create a Sass file `\*.ie[0-9]{1,2}.scss` to include CSS for Internet Explorer based on its version;
3. create any Sass file convention with a final name segment `.patten_[SOMETHING].scss` and create a custom configuration for `wc/loader/style.js`. The format of the configuration file is explained at length in the JSDoc for module `wc/style/loader`.

### Excluding Sass

If a particular component is never required its CSS may be excluded by adding it to the `excludes.txt` file. All Sass files particular to a specified component should be excluded. This will make the Sass output files smaller and improve performance. This is particularly important for applications which target mobile users.

## Further information

- [[Theme creation step by step]] gives a quick overview of creating a simple theme;
- [[Building]] for beginners;
- [[Debugging a theme]];
- [[Theme testing]];
- [[Theme server config]];
- [[Accessibility]];
- [[Internationalisation|Theme i18n]];
- [[Adding custom CSS]];
- [[Adding custom JavaScript]].

<!-- external links -->
[Font Awesome]: http://fontawesome.io/