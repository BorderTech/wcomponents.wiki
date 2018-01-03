WPanel appearance in the default theme is purposely minimal and can mostly be updated to meet branding standards by over-riding Sass variables and by extension.

The appearance of decorated [[Types|WPanel#type]] such as [[WPanel.Type.HEADER|WPanel#typeheader]], is a primary differentiator of applications from different themes. The theme appearance is all determined in CSS through the theme Sass source and is adjustable at theme build time and within an application using any theme. This section is concerned only with theme build-time options. For information about extending the appearance in a theme see [[Creating a theme]] and for application level changes see [[Adding custom CSS]]. In both cases the [[Theme class name conventions]] may prove useful.

## Core variables

The core CSS for WPanel is in `wc.panel.scss`. Much of this is built for theme overrides using Sass variables. The following tabulates the variables which affect WPanel.

|Sass var                 | Purpose                         | default      | Notes                             |
|-------------------------|---------------------------------|--------------|-----------------------------------|
|$wc-panel-feature-padding|Padding of Types FEATURE and BOX |$wc-gap-normal|Does not output any CSS if set to 0|
|$wc-panel-footer-padding |Padding of Type.FOOTER           |$wc-gap-normal|Does not output any CSS if set to 0|
|$wc-panel-header-padding |Padding of Type.HEADER           |$wc-gap-normal|Does not output any CSS if set to 0|
|$wc-header-h1-size-full  |Overrides the default h1 font size for h1 inside Type.HEADER |2.25rem|No CSS if set to -1|

## Responsive design configuration

If default responsive design is built into the theme the following Sass vars are available to manipulate facets of WPanel.

|Sass var                 | Purpose                         | default      | Notes                             |
|-------------------------|---------------------------------|--------------|-----------------------------------|
|$wc-gap-reduce-when-narrow|Reduce padding of Type.BOX, FEATURE and FOOTER |1|Size reduced to $wc-phone-gap-normal|
|$wc-header-h1-size-small |Set size of h1 in Type.HEADER    | 1rem         | ignored if set to -1                 |

Opt-in responsive design is also available for [[GridLayout|WPanel GridLayout]] and [[ColumnLayout|WPanel ColumnLayout]].

## Colours

Colours for decorated WPanels are defined as Sass vars and are left as plain as possible for ease of override. If any variable is set to `-1` the CSS using that colour is not output.

|Sass var                      | Purpose                           |default| Notes                                                                              |
|------------------------------|-----------------------------------|-------|------------------------------------------------------------------------------------|
|$wc-clr-panel-action-bg       |Background colour of Type.ACTION   |#fff   |defined as $std-color-white                                                         |
|$wc-clr-panel-action-border   |Border colour of Type.ACTION       |#880ce8|Uses $std-color-secondary                                                           |
|$wc-clr-panel-action-header-bg|Background of header of Type.ACTION|#880ce8|Uses $std-color-secondary                                                           |
|$wc-clr-panel-action-header-fg|Text of header of Type.ACTION      |#fff   |Uses $std-color-secondary-accent, not applied if $wc-clr-panel-action-header-bg = -1|
|$wc-clr-section-heading-bg    |Background of header of Type.CHROME|#45699f|Same as [[WSection]] header background                                              |
|$wc-clr-section-heading-fg    |Text of header of Type.CHROME      |#fff   |Same as [[WSection]] header text, not applied if $wc-clr-section-heading-bg = -1    |
|$wc-clr-panel-feature-bg      |Background of Type.FEATURE         |#f3f3f3|Uses $std-color-tertiary                                                            |
|$wc-clr-panel-feature-fg      |Text of Type.FEATURE               |#45699f|Uses $std-color-tertiary-accent, not applied if $wc-clr-panel-feature-bg = -1       |
|$wc-clr-panel-footer-bg       |Background of Type.FOOTER          |#f3f3f3|Uses $std-color-tertiary                                                            |
|$wc-clr-panel-footer-fg       |Text of Type.FOOTER                |#45699f|Uses $std-color-tertiary-accent, not applied if $wc-clr-panel-footer-bg = -1        |
|$wc-clr-panel-header-bg       |Background of Type.HEADER          |#45699f|Uses $std-color-primary                                                             |
|$wc-clr-panel-header-fg       |Text of Type.HEADER                |#fff   |Uses $std-color-primary-accent, not applied if $wc-clr-panel-header-bg = -1         |
