DataLists allow for significantly reduced network usage and some in-client performance optimisation for any application which uses a specific list of selectable options more than once in the entire application flow. It is especially useful if the list appears more than once in any given screen. This optimization comes from separating the loading of the option list from the loading of the underlying page and allows the option list to be cached by the browser. The list is then injected wherever it is needed without any additional download.

## Illustrative example

A typical example of this is a country code list. Take, for example, the case of a screen which includes a country of birth list for several people (such as all members of a family group). This country of birth list can be specified to be implemented using a DataList and the list of countries (possibly over 300) would only be dowloaded once.

Even for a single person it is common for screen to include a particular list several times. An application may, for example, provide lists for country of birth, country of citizenship and country of passport. These may be different lists and not an immediate candidate for data list. If, however, the application includes a review screen (as required to attain WCAG 2.0 compliance for a legally binding or financial transaction - [section 3.3.4 Error Prevention (Legal, Financial, Data)](http://www.w3.org/TR/UNDERSTANDING-WCAG20/minimize-error-reversible.html)) then the three lists, which will each be rather lengthy with a large number of options and some options being long text strings, will be repeated within the same application flow and using a DataList for these options will measurably improve performance.

## Implementing Components

The following WComponents may implement a cacheable data list:

* [[WDropdown]]
* [[WMultiDropdown]]
* [[WMultiSelect|WSingleSelect]]
* [[WSingleSelect]]
