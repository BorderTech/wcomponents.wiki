## Theme Internationalisation

The WComponents theme uses [i18next] for internationalisation.

Out of the box only English messages are available however you may add translations for any locale you wish to support.

The full list of messages keys and default text is available as a [gettext] pot file in the [wcomponents-i18n respository][pot]. Translators can use the pot file in a tool like [Poedit].

The translator will provide you with a `.po` or `.mo` file which you can convert to i18next JSON format using the [po2json.js] script in the `wcomponents-i18n` project. Instruction on its use are in the header comments of the script.

The JSON file can be provided on the classpath, by default in:

`resources/wc/theme/i18n`

The file itself should be named `{lang}.json` for example `fr-CA.json`.

## Further information

- [[i18n]] in WComponents
- [[Creating a theme]]

<!-- external links -->
[gettext]: https://www.gnu.org/software/gettext/manual/gettext.html
[i18next]: http://i18next.com/
[Poedit]: https://poedit.net/
[pot]: /BorderTech/wcomponents/tree/freddie/wcomponents-i18n/dist/pot
[po2json.js]: /BorderTech/wcomponents/tree/freddie/wcomponents-i18n/po2json.js
