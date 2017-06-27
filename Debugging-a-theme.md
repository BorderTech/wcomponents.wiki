## Debugging using the WComponents JAVA examples

The WComponents JAVA examples (module `wcomponents-examples`) allows client side debugging of live
samples with proper form submissions etc. This is required for some aspects of theme development,
especially debugging CSS, write-state, submission and AJAX issues.

The examples are run using the `wcomponents-examples-lde` module. This module may be configured with
a `local_app.properties` file to set some useful debugging options. The following configuration
properties allow you to use the debug versions of the JavaScript and CSS within the WComponents
examples.

```
bordertech.wcomponents.debug.enabled=true
# The next line is required for v1.3.x and earlier
# bordertech.wcomponents.debug.clientSide.enabled=true
```

### Using a locally built theme with the WComponent examples

The WComponent example application will use the bundled theme. This is the WComponent default theme
and is almost certainly not what you want to test. These run time properties are used to set a
different theme:

```
# Point to a localy built theme
# or theme not on the class path
bordertech.wcomponents.theme.content.path=/theme/
bordertech.wcomponents.lde.theme.dir=/PATH/TO/theme/target/classes/theme
# OR point to a theme on the class path
bordertech.wcomponents.theme.name=MY_THEME
```

### Changing the default session timeout

You can set a session session timeout using `bordertech.wcomponents.lde.session.inactive.interval`
for example 86400 will set a timeout of one day.

## Testing theme JavaScript

The WComponents theme uses [intern](https://theintern.github.io/) for JavaScript unit tests.

1. If you have a saucelabs account the following environment variables to run the tests online:
  - SAUCE_USERNAME
  - SAUCE_ACCESS_KEY
2. Invoke `mvn test` against the theme POM, if you have set up online testing environment then the
  tests will run in that environment.
3. Otherwise, to run the tests locally:
  - use the Maven jetty target `mvn jetty:start` and then navigate to `http://localhost:8080/target/`; or
  - if selenium-standalone and appropriate web drivers are installed set
    [[build properties|Building#theme-build-options]] to run a local selenium test:
    ``` xml
<!-- the tunnel type -->
<property name="intern.tunnel" value="SeleniumTunnel" />
<!-- set your installed drivers -->
<property name="intern.tunnel.options"
      value="drivers: [ 'chrome', 'firefox', 'safari' ]" />
<!-- set the environments to test -->
<property name="test.environments"
      value="{ browserName: 'firefox' },
      { browserName: 'safari' , platform: 'MAC'},
      { browserName: 'chrome' }"/>
<!--
  Optionally set a reporters line,
  this example is for LCOV coverage report
-->
<property name="intern.reporters"
      value="reporters: [{id: 'LcovHtml',
      directory: '/PATH/TO/OUTPUT/reports'}],"/>
    ```

## Further information

- [[Creating a theme]].
- [[Theme creation step by step]] gives a quick overview of creating a simple theme.
- [[Theme server config]].
- [[Accessibility]].
