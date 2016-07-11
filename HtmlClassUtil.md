HtmlClassUtil is a utility class which supplies a set of commonly used HTML class attribute values which can be used in conjunction with `setHtmlClass(String)` (see [[WComponents HTML class property]]). These values are exposed as an enum `HtmlClassUtil.HtmlClassName`.

## Contents
<!-- TOC depthFrom:2 depthTo:3 withLinks:1 updateOnSave:0 orderedList:0 -->

- [Available class values](#available-class-values)
- [Icons](#icons)
- [Related topics](#related-topics)

<!-- /TOC -->
## Available class values
|Purpose             |HtmlClassUtil enum value|HTML class value |
|--------------------|------------------------|-----------------|
|centre align content|ALIGN_CENTER            |`wc-align-center`|
|left align content  |ALIGN_LEFT              |`wc-align-left`  |
|right align content |ALIGN_RIGHT             |`wc-align-right` |
|horizontal scrolling|HORIZONTAL_SCROLL       |`wc-hscroll`     |
|move out of viewport|OFF_SCREEN              |`wc-off`         |
|use inbuilt responsive design for a component (where this is opt-in)|RESPOND|`wc-respond`|

## Icons
Three enum values are supplied to help attach an icon to a component.

|Purpose                                        |enum value |HTML class value|
|-----------------------------------------------|-----------|----------------|
|use a theme icon as the component's content    |ICON       |`wc-icon`       |
|use a theme icon before the component's content|ICON_BEFORE|`wc-icon-before`|
|use a theme icon after the component's content |ICON_AFTER |`wc-icon-after` |

These three classes must be used in conjunction with a means to attach the actual icon. This is most easily undertaken by using a value from [Font Awesome](http://fontawesome.io) which ships with WComponents.

HtmlClassUtil provides short-cuts to include the following icons in any of:
* as component content (or before any other content but without a space between the icon and other content);
* before the content with a small space between the icon and the content; or
* after the content with a small space between the content and the icon.

|Icon type  |enum value  |"after" value     |"before" value     |
|-----------|------------|------------------|-------------------|
|help       |ICON_HELP   |ICON_HELP_AFTER   |ICON_HELP_BEFORE   |
|information|ICON_INFO   |ICON_INFO_AFTER   |ICON_INFO_BEFORE   |
|warning    |ICON_WARN   |ICON_WARN_AFTER   |ICON_WARN_BEFORE   |
|error      |ICON_ERROR  |ICON_ERROR_AFTER  |ICON_ERROR_BEFORE  |
|success    |ICON_SUCCESS|ICON_SUCCESS_AFTER|ICON_SUCCESS_BEFORE|
|add        |ICON_ADD    |ICON_ADD_AFTER    |ICON_ADD_BEFORE    |
|delete     |ICON_DELETE |ICON_DELETE_AFTER |ICON_DELETE_BEFORE |
|edit       |ICON_EDIT   |ICON_EDIT_AFTER   |ICON_EDIT_BEFORE   |
|save       |ICON_SAVE   |ICON_SAVE_AFTER   |ICON_SAVE_BEFORE   |
|search     |ICON_SEARCH |ICON_SEARCH_AFTER |ICON_SEARCH_BEFORE |
|cancel     |ICON_CANCEL |ICON_CANCEL_AFTER |ICON_CANCEL_BEFORE |

## Related topics
* [[WComponents HTML class property]]
* [[Theme class name conventions]]
* [[Adding custom CSS]]
* [[List of WComponents]]
