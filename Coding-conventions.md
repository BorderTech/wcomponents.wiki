## Java coding conventions

The Java coding conventions are found in sun_checks_wc.xml. The conventions mostly follow CheckStyle default conventions but with the following significant changes:

- **Indentation** must be using the TAB character;
- No trailing whitespace;
- Type names **must** be in the format `^[A-Z][a-zA-Z0-9]*(_Test|_Suite)?$`;
- Unused import checking will process JavaDoc;
- Preferred line length is **120** characters;
- White space after tokens are modified (see the XML)
- AvoidNestedBlocks check allows in switch case;
- Inline conditionals **are allowed**;
- Hidden field checking is modified (see the XML);
- Check [DesignForExtension](http://checkstyle.sf.net/config_design.html) is **not** enforced;

Please note that the variations from the CheckStyle defaults are marked in sun_checks_wc.xml with a comment marker `<!-- WC -->`

## Theme code standards

The following comprises the expected code standards for the core WComponents theme code. This is a work in progress.

### General theme coding standards

The following apply to all code in the WComponents default theme:

- maximum line length is 150 characters and may be exceeded where a break would cause parsing or reading issues;
- code indentation is made using the **TAB** character;
- the source of truth for attribute names is the XML schema; and
- code should comply with relevant standards as defined by:

  - [Ecma International](http://www.ecma-international.org/default.htm) for [JavaScript](http://www.ecma-international.org/publications/standards/Ecma-262.htm);
  - [W3C](http://www.w3.org/) for [CSS](http://www.w3.org/Style/CSS/), [XSLT](http://www.w3.org/TR/xslt), [XPath](http://www.w3.org/TR/xpath/) and [SVG](http://www.w3.org/Graphics/SVG/);
  - [WHATWG](https://whatwg.org/) for [HTML5](https://html.spec.whatwg.org/). **Note:** the HTML5 specification copy republished and amended by the W3C is **not** to be used as it does not accurately reflect the HTML5 specification and provides no easily accessible documentation of the changes made by the W3C to the WHATWG specification. For further details see the [note in the WHATWG specification](https://html.spec.whatwg.org/multipage/introduction.html#is-this-html5?); or
  - other relevant standards body for other technologies.

### JavaScript coding standards

The JavaScript coding standards are described in the file [wcomponents-theme/src/main/js/wc/README.md](https://github.com/BorderTech/wcomponents/blob/release2/wcomponents-theme/src/main/js/wc/README.md). The actual rules are in the [.eslintrc](https://github.com/BorderTech/wcomponents/blob/release2/wcomponents-theme/.eslintrc) file.

### Sass coding standards

The Sass coding standards are described in the file [wcomponents-theme/src/main/sass/README.md](https://github.com/BorderTech/wcomponents/blob/release2/wcomponents-theme/src/main/sass/README.md). We do not currently lint on build the way we do for JavaScript but we recommend linting using [sass-lint](https://github.com/sasstools/sass-lint). Sass lint rules are in the [.sass-lint.yml](https://github.com/BorderTech/wcomponents/blob/release2/wcomponents-theme/.scss-lint.yml) file and mostly comply with sass-lint defaults.

### XSLT coding standards

The XSLT coding standards are described in the file [wcomponents-theme/src/main/xslt/README.md](https://github.com/BorderTech/wcomponents/blob/release2/wcomponents-theme/src/main/xslt/README.md). XSLT is not linted. If it is bad your build _may_ fail or you _may_ just end up with a blank page when you load your site. We will probably never get to this since we aim to replace the XSLT with web components.
