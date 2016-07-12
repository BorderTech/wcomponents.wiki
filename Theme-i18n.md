<!-- TOC depthFrom:2 depthTo:3 withLinks:1 updateOnSave:0 orderedList:0 -->

- [Default Locale](#default-locale)
	- [Incomplete resource bundles](#incomplete-resource-bundles)
- [Creating reusable i18n resources](#creating-reusable-i18n-resources)
	- [Binding message keys](#binding-message-keys)
- [Consuming i18n "messages"](#consuming-i18n-messages)
	- [Using i18n resources in Javascript](#using-i18n-resources-in-javascript)
	- [Using i18n resources in XSLT](#using-i18n-resources-in-xslt)
- [Further information](#further-information)

<!-- /TOC -->
The theme provides a mechanism to cater for internationalization (i18n) of messages and any other resource that would otherwise be a hard-coded string (for example date masks on a date field).

Internationalization works by creating "resource bundles" for different "locales". These resource bundles provide key/value pairs which map "constant" keys to "variable" values depending on which locale has been selected.

## Default Locale
Whether or not you define your own i18n resource bundles or specify a locale the theme will always load a resource bundle. The default resource bundle used by the theme is determined at build time by setting the ANT property: "default.i18n.locale".

For example to set the default locale to "en_US": `<property name="default.i18n.locale" value="en_US"/>`

### Incomplete resource bundles
It is IMPORTANT that your default locale is complete, in that you have provided a value for every i18n key. This is because other locales are permitted to be incomplete, in which case they will inherit the definition from the default locale.

For example, if you fail to provide a translation for the hypothetical "first_day_of_week" message in your French resource bundle it will inherit the definition from the default locale, in which case your French users would probably see "Monday" instead of "lundi" for the first day of the week.

## Creating reusable i18n resources
You must define your i18n mappings in the i18n source directory as Java properties files. The locale each properties file applies to is determined by its name, where the last part of the filename before the ".properties" is taken to be the locale.

For example to define properties that will become part of the "en_US" locale we ensure the file name ends with "en_US.properties" like so: `wc.dayName.en_US.properties`

The format of each property is: `property name="MESSAGE_KEY" value="MESSAGE_VALUE"`.

For example, in `wc.dayName.en_US.properties` we may find a mapping such as this: `${first_day_of_week}=Monday`,  in `wc.dayName.fr.properties` we would perhaps find this: `${first_day_of_week}=lundi` and in `wc.dayName.de.properties` this: `${first_day_of_week}=Montag`.

### Binding message keys
While not strictly necessary we recommend that you do not hard-code the message keys, which is why, in the example above, the key (`${first_day_of_week}`) is actually a property itself.

These properties must be defined in the regular "properties" files, not the i18n properties. We would expect to find something like this: `first_day_of_week=day_1`. This means anywhere you want to use this message you can simply use the "first_day_of_week" property without caring what string this is actually replaced with.

## Consuming i18n "messages"

### Using i18n resources in Javascript
Messages used in Javascript can utilize "printf" tokens (see: http://php.net/manual/en/function.printf.php).

Any javascript can call on the "wc/i18n" which provides a public method for retrieving messages by passing in the message key. For example:

``` javascript
var day1 = i18n.get("${first_day_of_week}");
```

Which, after the ANT build has completed and properties have been substituted, will look something like this:

``` javascript
var day1 = i18n.get("day_1");
```

If this method is passed additional arguments these are interpreted as printf arguments and inserted into the message accordingly.

This description was accurate at time of writing but the definitive documentation on this class is to be found in its JSDoc.

### Using i18n resources in XSLT
I18n messages will automatically be injected into XSL stylesheets as a global parameters. So in your xsl you can access them as you would any other xsl variable or parameter. For example:
``` xml
<span>
	<xsl:value-of select="$$${first_day_of_week}"/>
</span>
```

Note the triple '$'. This is to allow for the property substitution that ANT does during the build phase and the special meaning of the '$' symbol. In the built XSL file we will end up with something like this:
``` xml
<span>
	<xsl:value-of select="$day_1"/>
</span>
```

## Further information
* [[i18n]] in WComponents
* [[Creating a theme]]
