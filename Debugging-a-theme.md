## Debugging using the WComponents JAVA examples

The WComponents JAVA examples (module wcomponents-examples) allows client side debugging of live samples with proper form
submissions etc. This is required for some aspects of theme development, especially debugging CSS, write-state,
submission and AJAX issues.

The examples are run using the wcomponents-examples-lde module. This module may be configured with a local_app.properties
file to set some useful debugging options. The following configuration properties allow you to use the debug versions of
the JavaScript and CSS within the WComponents examples.

```
bordertech.wcomponents.debug.enabled=true
bordertech.wcomponents.debug.clientSide.enabled=true
```

### Using a locally built theme with the WComponent examples

The WComponent example application will use the bundled theme. This is the WComponent default theme and is almost
certainly not what you want to test. These run time properties are used to set a different theme:
```
bordertech.wcomponents.theme.content.path=/theme/
bordertech.wcomponents.lde.theme.dir=/PATH/TO/theme/target/classes/theme
bordertech.wcomponents.theme.name=MY_THEME
```

### Changing the default session timeout

You can set a session session timeout using `bordertech.wcomponents.lde.session.inactive.interval` for example 86400 will set a
timeout of one day.

### Using client-side XSLT

It can sometimes be useful to use client-side XSLT in the WComponents LDE. This is especially useful if you are doing frequent theme code changes as you will be able to use a static theme rather than getting it off the claspath (which would entail restarting the examples LDE). To do this set the following in local_app.properties:
```
bordertech.wcomponents.xslt.enabled=false
```

## Testing theme JavaScript

The WComponents theme uses [intern](https://theintern.github.io/) for JavaScript unit tests.

1. If you have a saucelabs account the following environment variables to run the tests online:
  * SAUCE_USERNAME
  * SAUCE_ACCESS_KEY
2. Invoke `mvn test` against the theme POM, if you have set up online testing environment then the tests will run in that environment.
3. Otherwise, to run the tests locally use the Maven jetty target `mvn jetty:start` and then navigate to `http://localhost:8080/target/`

## Further information

* [[Creating a theme]].
* [[Theme creation step by step]] gives a quick overview of creating a simple theme.
* [[Theme server config]].
* [[Accessibility]].
