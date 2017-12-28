## Theme Internationalisation

The WComponents theme uses [i18next](http://i18next.com/) for internationalisation.

Out of the box only English messages are available however you may add translations for any locale you wish to support.

The full list of messages keys and default text is available as a [gettext](https://www.gnu.org/software/gettext/manual/gettext.html) pot file in the [wcomponents-i18n respository](/BorderTech/wcomponents/tree/danni/wcomponents-i18n/dist/pot). Translators can use the pot file in a tool like [Poedit](https://poedit.net/).

The translator will provide you with a `.po` or `.mo` file which you can convert to i18next JSON format using the [po2json.js](/BorderTech/wcomponents/tree/danni/wcomponents-i18n/po2json.js) script in the `wcomponents-i18n` project. Instruction on its use are in the header comments of the script.

The JSON file can be provided on the classpath, by default in:

`resources/wc/theme/i18n`

The file itself should be named `{lang}.json` for example `fr-CA.json`.

## Further information

- [[i18n]] in WComponents
- [[Creating a theme]]
