WSeparator is a component used to provide a visual separator between [[WMenuItem]]s and [[WSubMenu]]s within a [[WMenu]] or [[WSubMenu]].

## Use of WSeparator

WSeparator may be added to [[WMenu]], [[WMenuItemGroup]] or [[WSubMenu]].

### Over use of WSeparator

The design of [[WMenu]] is such that [[WSeparator]] is generally unnecessary.

You should definitely **not** specify a WSeparator between every item in a menu or sub-menu.

As a design paradigm you should look to the use of menu separators within desktop applications. You will notice that separators are used sparingly and only to group sets of similar commands where a submenu is either not available or inappropriate.

### Separators between hide-able components

One issue to be aware of is that [[WSubMenu]] and [[WMenuItem]] may be hidden but WSeparator cannot. There may be UI consequences of the over use of WSeparator if items which are separated are hidden. For example if all [[WMenuItem]]s in a [[WSubMenu]] are specified as being separated using a WSeparator and some of those [[WMenuItem]]s are hidden then the UI will appear to have consecutive separators.

## Use of WSeparator within a WTabSet

Whilst currently included in the schema for [[WTabSet]] there is no support for inclusion of separators in a tabset since:

* the WAI-ARIA tabset and tab roles do not have any corresponding entity for separators;
* separators are rendered unnecessary by the design of WTab and WTabSet.

## Related components

* [[WMenu]]
* [[WMenuItem]]
* [[WMenuItemGroup]]
* [[WSubMenu]]

## Further information

* [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WSeparator.html);
* [SchemaDoc](http://bordertech.github.io/wcomponents/schema/separator_xsd.html);
* [[List of WComponents]].
