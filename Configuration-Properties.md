# Configuring the WComponents library

The WComponents library is configured using the Apache Configuration API. This allows developers to programmatically integrate the WComponents configuration with whatever mechanism is used to configure their applications.

## The default WComponents configuration

The default configuration provided with the WComponents library is enough to run a simple application without any additional debugging.

Direct use of the internal configuration mechanism is discouraged as the implementation may change without notice. This configuration mechanism does prove useful during development though as it provides a quick way to test WComponents configuration options.

The internal configuration searches for property files in the working directory and the classpath (including within jars). The property files are loaded in 3 stages since loading order is classpath dependent:

1. WComponents Internal properties

    Internal properties are first loaded from the "wcomponents.properties" files. Applications should not place any WComponents properties in files with this name as they may be overridden by the internal properties depending on the loading order.

2. Application properties

    The next set of properties files which are loaded are application properties from files named "wcomponents-app.properties". Applications wishing to configure WComponents using the internal configuration mechanism should place their WComponents properties in these files.

3. Developer/environment properties

    The last properties which are loaded are local/developer properties from files named "local_app.properties". Only environment-specific properties should be placed in these files; for example port numbers or LDE properties.

## Integrating WComponents configuration with your application's using the Config class

The util.Config class is used to read or modify the current configuration. One-off initialisation should be done as early as possible - before any WComponents are created. The easiest place to do this is in the static initializer of your WServlet class, as shown in the code below.

``` java
public class MyAppServlet extends WServlet {
    static {
        // Perform 1-time configuration of WComponents
        MyAppWComponentConfigBridge.configureWComponents();
    }

    // etc
}
```

The "MyAppWComponentConfigBridge" should act as a bridge between how your application is configured, and the
WComponents configuration. An example implementation is shown below. It uses the CompositeConfiguration class to create a Configuration which is a composite of the application's configuration and the internal WComponents configuration. Any parameters set in the application's configuration will automatically override those in the default WComponents configuration.

``` java
import java.util.*;

import org.apache.commons.configuration.CompositeConfiguration;
import org.apache.commons.configuration.Configuration;
import org.apache.commons.configuration.MapConfiguration;

import com.github.bordertech.wcomponents.util.Config;

public final class MyAppWComponentConfigBridge {
   private static boolean initialized = false;

   public static synchronized void configureWComponents() {
      if (!initialized) {
         // Read your application properties and wrap them in a configuration
         Properties myApplicationProperties = MyApplicationUtil.readProperties();
         Configuration myApplicationConfig = new MapConfiguration(myApplicationProperties);

         // The composite configuration is created using a MapConfig as the top-level, to
         // protect against WComponents modifying the config which is used by the rest of your application.
         CompositeConfiguration config = new CompositeConfiguration(new MapConfiguration(new HashMap<String, Object>()));

         config.addConfiguration(myApplicationConfig); // Application config first
         config.addConfiguration(Config.getInstance()); // Internal WComponents config next

         // Now set the WComponents config to the composite configuration.
         Config.setConfiguration(config);

         initialized = true;
      }
   }
}
```

The following methods in the Config class are useful for unit testing:

* `reset()` - will restore the default WComponents internal configuration.

* `copyConfiguration(Configuration)` - will perform a deep-copy of the given configuration. This is useful when you need to create a backup copy of the current configuration before modifying it for a particular test.

Configuration parameters can be read from the current configuration as follows:

``` java
Config.getInstance().getString("someParameter");
```

## Example properties file

The WComponents distribution includes a file named "example_local_app.properties". This file contains example configuration settings which are useful for developers. It can be easily modified and for use with the default internal configuration during development .

## Factory parameters

The WComponents library uses a generic Factory class to instantiate implementations of different interfaces. The factory uses the configuration to map interfaces to implementations.

The factory parameters keys are all prefixed with `bordertech.wcomponents.factory.impl.`, with the rest of the key being the fully qualified name of the interface. The value of the parameter must be the fully qualified name of the implementing class. For example, to use the "com.myapp.MyLookupTable" implementation for the `com.github.bordertech.wcomponents.util.LookupTable` interface, you would set:
```
bordertech.wcomponents.factory.impl.com.github.bordertech.wcomponents.util.LookupTable = com.myapp.MyLookupTable
```

## Complete list of configuration options
The complete list of configuration options can be found in the class `ConfigurationProperties` in wcomponents-core.
### Deployment configuration

<table>
<thead>
<th>Parameter key</th><th>Description</th><th>Default value</th>
</thead>
<tbody>
<tr>
	<td>bordertech.&#8203;wcomponents.&#8203;servlet.&#8203;support.&#8203;path</td>
	<td>The URL relative path to the WServlet which provides support services in a portlet environment.</td>
	<td>null</td>
</tr>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;theme.&#8203;content.&#8203;path</td>
	<td>The URL relative path to the web content for the theme. This is only necessary when deploying themes in a web-app separate to those provided by WComponents. eg bordertech.wcomponents.theme.content.path=/themes/html/${bordertech.wcomponents.theme.name}. If the path is not set or blank, then the theme resources are loaded via the application servlet. To use the application servlet, the servlet mapping must include a wildcard (eg /myapp/*).</td>
	<td>/theme/</td>
</tr>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;theme.&#8203;name</td>
	<td>This parameter controls which theme is used.</td>
	<td>wcomponents-theme</td>
</tr>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;application.&#8203;icon.&#8203;url</td>
	<td>The URL for the application icon.</td>
	<td>null</td>
</tr>
</tbody>
</table>

### Application behaviour

<table>
	<thead>
<th>Parameter key</th><th>Description</th><th>Default value</th>
</thead>
<tbody>
<tr>
	<td>bordertech.&#8203;wcomponents.&#8203;i18n.&#8203;baseName </td>
	<td>This configuration parameter is used to set the resource bundle base name for applications which have been
		internationalised.</td>
	<td>null</td>
</tr>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;integrity.&#8203;terminate.&#8203;mode</td>
	<td>This flag controls whether the integrity issues will result in an exception ('true') or logged warning
		('false'). See the Integrity class for more detail.</td>
	<td>false</td>
</tr>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;logout.&#8203;url</td>
	<td>The logout URL controls where the user's browser will be directed to when the Request.logout() method is
		called.</td>
	<td>null</td>
</tr>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;servlet.&#8203;handleErrorWithFatalErrorPageFactory</td>
	<td>This flag controls whether the error page factory is used to display error pages. A value of 'false' indicates that the default error handling should be used, and 'true' will delegate the error handling to an instance of the FatalErrorPageFactory.</td>
	<td>false</td>
</tr>
<tr>
<td>com.&#8203;github.&#8203;bordertech.&#8203;wcomponents.&#8203;servlet.&#8203;WServlet.&#8203;handleErrorWithFatalErrorPageFactory</td>
	<td>Deprecated old format of parameter bordertech.&#8203;wcomponents.&#8203;servlet.&#8203;handleErrorWithFatalErrorPageFactory</td>
	<td>false</td>
</tr>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;servlet.&#8203;subsessions.&#8203;enabled</td>
	<td>This flag controls whether to allow users to have multiple sub-sessions per user session. Some browsers share browser session cookies between windows and tabs, which leads to multiple windows/tabs operating off the same HTTP session instance on the server. Turning on this option lets WComponents try to differentiate between different windows/tabs and offer each one a different "sub-session". NOTE: This feature should be considered experimental as it has not been thoroughly tested. NOTE: This feature will not work in a Portal environment.</td>
	<td>false</td>
</tr>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;stickyFocus</td>
	<td>This flag controls whether keyboard focus should be remembered between requests. This should be set to false in a portlet environment, otherwise multiple portlets will be trying to set focus.</td>
	<td>false</td>
</tr>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;terminateSessionOnError</td>
	<td>This flag controls whether the user session should be terminated if there is an unhandled error. Setting the value to 'true' will invalidate the user session on error.</td>
	<td>false</td>
</tr>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;UIManager.&#8203;renderer.&#8203;*</td>
	<td>These parameters can be used to override the default renderers for components. For example, an alternative layout for a "com.foo.Bar" component could be configured by: <br />
    <code>borderTech.wcomponents.UIManager.renderer.com.foo.Bar = com.foo.x.BarRenderer</code></td>
	<td>n/a</td>
</tr>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;velocity.&#8203;macroLibrary</td>
	<td>This setting allows developers to create velocity macro libraries. The value should be the path(s) to the
		library .vm file(s).</td>
	<td>null</td>
</tr>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;wrongStep.&#8203;redirect.&#8203;url</td>
	<td>The URL to redirect to when a step error occurs. The default behaviour is to ignore the request and notify the application of the step error. Setting a URL will cause the user to be redirected to the provided URL.</td>
	<td>null</td>
</tr>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;factory.&#8203;impl.&#8203;com.&#8203;github.&#8203;wcomponents.&#8203;util.&#8203;LookupTable</td>
	<td>Controls which lookup table is used. This must be set to the fully qualified name of a class which implements the LookupTable interface.</td>
	<td>null</td>
</tr>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;factory.&#8203;impl.&#8203;com.&#8203;github.&#8203;wcomponents.&#8203;FatalErrorPageFactory</td>
	<td>Controls which FatalErrorFactory is used. This must be set to the fully qualified name of a class which implements the FatalErrorPageFactory interface.</td>
	<td>The default error factory</td>
</tr>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;timoutWarning.&#8203;timeoutPeriod</td>
	<td>Sets the default TIMEOUT interval, being the time in  seconds before the application session will time out so that the user may be warned when this is imminent. The default of 0 uses the http session timeout.</td>
	<td>0</td>
</tr>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;timoutWarning.&#8203;warningPeriod</td>
	<td>Sets the default WARNING interval, being the time in seconds before a timeout period is reached in which the user is warned that their session is about to timeout.</td>
	<td>300</td>
</tr>
</tbody>
</table>

### Performance

<table>
<thead>
<th>Parameter key</th><th>Description</th><th>Default value</th>
</thead>
<tbody>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;dataListCaching.&#8203;enabled</td>
	<td>Globally enables/disables client-side caching of data lists. Set this parameter to 'true' to enable client-side caching.</td>
	<td>false</td>
</tr>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;velocity.&#8203;cacheTemplates.&#8203;enabled</td>
	<td>This flag controls whether velocity templates are cached. Setting the flag to 'false' disables template caching.</td>
	<td>true</td>
</tr>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;whitespaceFilter.&#8203;enabled</td>
	<td>The white space filter removes HTML comments and redundant white space from the XML output. Setting this parameter to 'false' will disable the filter. This is useful for development, as it makes the XML page source easier to read.</td>
	<td>true</td>
</tr>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;check.&#8203;duplicate.&#8203;ids.&#8203;enabled</td>
	<td>This flag controls if component ids should be checked for duplicates. As verifying requires extra resources and memory, this can be disabled if required. Projects are encouraged to at least have this set true in non-production environments.</td>
	<td>true</td>
</tr>
</tbody>
</table>

### Developer / debugging

<table>
<thead>
<th>Parameter key</th><th>Description</th><th>Default value</th>
</thead>
<tbody>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;debug.&#8203;enabled</td>
<td>Set this to 'true' to enable debugging features in WComponents.</td>
<td>false</td>
</tr>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;debug.&#8203;clientSide.&#8203;enabled</td>
<td>Set this parameter to 'true' in order to visualise the structural breakdown of the application and/or to undertake client-side debugging.</td>
<td>false</td>
</tr>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;debug.&#8203;validateXML.&#8203;enabled</td>
<td>Set this to 'true' to enable validation of XML  output. The debug flag must also be true.</td>
<td>false</td>
</tr>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;developer.&#8203;clusterEmulation.&#8203;enabled</td>
<td>Simulates what would happen if the UIContext was serialized due to clustering of servers. The UIContext is serialized/deserialized after each request if this parameter is set to 'true'.</td>
<td>false</td>
</tr>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;developer.&#8203;errorHandling.&#8203;enabled</td>
<td>Set this to true to enable "developer friendly" errors (e.g. inclusion of stack-traces). This should not be turned on in production environments.</td>
<td>false</td>
</tr>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;developer.&#8203;UIContextDump.&#8203;enabled</td>
<td>Setting this flag to true will dump the UIContext contents to the log after each render. This can be useful when trying to reduce application session memory usage.</td>
<td>false</td>
</tr>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;test.&#8203;selenium.&#8203;browsers</td>
<td>If using the MultiBrowserRunner to run Selenium tests in multiple browsers, this parameter must be set to the browsers to use.</td>
<td>null</td>
</tr>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;test.&#8203;selenium.&#8203;runParallel</td>
<td>Setting this flag to 'true' will enable Selenium tests using different browsers to run in parallel.</td>
<td>false</td>
</tr>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;velocity.&#8203;debugLayout</td>
<td>If this flag is set to 'true', markers will be added to the XML output to indicate the start and end of velocity templates.</td>
<td>false</td>
</tr>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;velocity.&#8203;fileTemplatesDir</td>
<td>If this setting is non-null, velocity templates will be loaded from the given directory. This is good for developers, who can point into their source tree directly. Templates will not be cached in this case.</td>
<td>null</td>
</tr>
</tbody>
</table>

### LDE configuration

<table>
<thead>
<th>Parameter key</th><th>Description</th><th>Default value</th>
</thead>
<tbody>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;lde.&#8203;component.&#8203;to.&#8203;launch</td>
<td>Set this to the fully qualified name of the WComponents class which you want to run in the LDE.</td>
<td>null</td>
</tr>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;lde.&#8203;devToolkit.&#8203;enabled</td>
<td>Setting this flag to 'true' adds a developer toolkit to the UI.</td>
<td>false</td>
</tr>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;lde.&#8203;server.&#8203;port</td>
<td>Use this parameter to change the port on which the LDE is run. You may wish to use different port numbers for different projects, so that multiple LDE instances can be run simultaneously.</td>
<td>8080</td>
</tr>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;lde.&#8203;server.&#8203;realm.&#8203;file</td>
<td>If you are using security constraints in your web.xml, you will need a Jetty HashUserRealm properties file. This parameter should be set to the path of the properties file. The format for each line in the properties file should be: &lt;username&gt;:&lt;password&gt;[,&lt;rolename&gt; ...] For example: steve:stevespassword,admin,user</td>
<td>null</td>
</tr>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;lde.&#8203;session.&#8203;inactive.&#8203;interval</td>
<td>The LDE session timeout interval, in seconds. If this is set to zero, the default Jetty session timeout is used.</td>
<td>0</td>
</tr>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;lde.&#8203;session.&#8203;loadPersisted</td>
<td>If set to 'true', new sessions will be loaded from a previously serialized session. This can be set independently from the "persist" parameter, to take a snapshot of an application and always start in the same state. The usual long-term serialization restrictions still apply, e.g. changing classes' serial version ids.</td>
<td>false</td>
</tr>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;lde.&#8203;session.&#8203;persist</td>
<td>If set to 'true', the session will be serialized after each request.</td>
<td>false</td>
</tr>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;lde.&#8203;show.&#8203;memory.&#8203;profile</td>
<td>Sets this flag to 'true' display the memory profile in the LDE.</td>
<td>false</td>
</tr>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;lde.&#8203;shutdown.&#8203;enabled</td>
<td>Setting this to 'true' enables remote shutdown of the LDE, and is used by the LDE shut down any other instance when a new LDE is started.</td>
<td>false</td>
</tr>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;lde.&#8203;theme.&#8203;dir</td>
<td>This parameter allows developers to configure the LDE to use an external theme. It should be set to the filesystem directory containing the theme.</td>
<td>null</td>
</tr>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;lde.&#8203;webdocs.&#8203;dir</td>
<td>This parameter allows the developer to configure the LDE to use a different set of servlets (defined in a web.xml) and additional static web content.</td>
<td>null</td>
</tr>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;lde.&#8203;resource.&#8203;dir</td>
<td>This parameter allows the developer to configure the LDE to load additional static web content.</td>
<td>null</td>
</tr>
</tbody>
</table>

### Selenium configuration

<table>
<thead>
<th>Parameter key</th><th>Description</th><th>Default value</th>
</thead>
<tbody>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;test.&#8203;selenium.&#8203;pageReadyTimeout</td>
<td>Use this parameter to change the maximum number of seconds Selenium will wait for the WComponent page to be ready, including Ajax.</td>
<td>10</td>
</tr>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;test.&#8203;selenium.&#8203;pageReadyPollInterval</td>
<td>Use this parameter to change the number of milliseconds between poll attempts for the 'page ready' check</td>
<td>50</td>
</tr>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;test.&#8203;selenium.&#8203;implicitWait</td>
<td>Use this parameter to change the the number of seconds to wait for a component to appear on the page if it was not found.</td>
<td>5</td>
</tr>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;test.&#8203;selenium.&#8203;screenWidth</td>
<td>Use this parameter to change the width of the screen in pixels</td>
<td>1920</td>
</tr>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;test.&#8203;selenium.&#8203;screenHeight</td>
<td>Use this parameter to change the height of the screen in pixels</td>
<td>1080</td>
</tr>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;test.&#8203;selenium.&#8203;driverTypes</td>
<td>Used by the JUnit MultiBrowserRunner to configure which WebDriver types to run the annotate test against.</td>
<td>com.github.bordertech.&#8203;wcomponents.test.&#8203;selenium.driver.&#8203;PhantomJSWebDriverType</td>
</tr>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;test.&#8203;selenium.&#8203;runParallel</td>
<td>Used by the JUnit MultiBrowserRunner to configure whether different WebDriver types should test in parallel</td>
<td>false</td>
</tr>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;test.&#8203;selenium.&#8203;launchServer</td>
<td>Used by the WComponentSeleniumTestCase to determine whether to launch the LDE during start-up.
Configurable on a per-test basis by appending the test class name to the end of the parameter, e.g.: bordertech.&#8203;wcomponents.&#8203;test.&#8203;selenium.&#8203;launchServer.&#8203;com.site.MyTest=&#8203;true
</td>
<td>false</td>
</tr>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;test.&#8203;selenium.&#8203;serverUrl</td>
<td>Used by the WComponentSeleniumTestCase to configure a non-LDE URL during start-up. Will be ignored if launchServer is set to true. Configurable on a per-test basis by appending the test class name to the end of the parameter, e.g.: bordertech.&#8203;wcomponents.&#8203;test.&#8203;selenium.&#8203;serverUrl.&#8203;com.site.MyTest=&#8203;http://localhost/app</td>
<td>null</td>
</tr>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;test.&#8203;selenium.&#8203;webdriver</td>
<td>Used by ParameterizedWebDriverType to set which WebDriver implementation to use.
Configurable on a per-test basis by appending the test class name to the end of the parameter, e.g.: bordertech.&#8203;wcomponents.&#8203;test.&#8203;selenium.&#8203;webdriver.&#8203;com.site.MyTest=&#8203;com.openqa.selenium.phantomjs.PhantomJSDriver</td>
<td>com.openqa.&#8203;selenium.phantomjs.&#8203;PhantomJSDriver</td>
</tr>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;test.&#8203;selenium.&#8203;systemProperties</td>
<td>Configures a list of system properties to be set prior to creating the WebDriver.</td>
<td>null</td>
</tr>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;test.&#8203;selenium.&#8203;{0}.&#8203;capabilities</td>
<td>This parameter allows specific capabilities to be set for each WebDriverType.
The parameter {0} is equal to the String returned by WebDriverType.getDriverTypeName()</td>
<td>null</td>
</tr>
</tbody>
</table>

### Misc.

<table>
<thead>
<th>Parameter key</th><th>Description</th><th>Default value</th>
</thead>
<tbody>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;version</td>
<td>The current version of WComponents in use.</td>
<td>n/a</td>
</tr>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;mimeType.&#8203;*</td>
<td>These parameters are for file-suffix to mime-type mapping for e.g. serving up static content using the theme servlet. For example, the value of the `bordertech.wcomponents.mimeType.css` parameter is used to determine the mime-type for CSS files. The value of the parameter `bordertech.wcomponents.mimeType.defaultMimeType` is used when there is no explicit mapping.</td>
<td>n/a</td>
</tr>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;parameters.&#8203;useSystemProperties</td>
<td>This flag allows system properties to be merged at the end of the loading parameters process.</td>
<td>false</td>
</tr>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;parameters.&#8203;dump.&#8203;console</td>
<td>This flag allows parameters to be dumped to the console after being loaded.</td>
<td>false</td>
</tr>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;parameters.&#8203;system.&#8203;*</td>
<td>Parameters with this prefix will be dumped into the System parameters. Not for general use.</td>
<td>n/a</td>
</tr>
<tr>
<td>bordertech.&#8203;wcomponents.&#8203;bean.&#8203;logic.&#8203;correct</td>
<td>This flag allows bean containers, with a bean property set, to pass the correct bean value to its child bean components. Defaults to "false" for backward compatibility and is an "opt in". This parameter is deprecated and will be removed in a future release and the correct logic always used. Projects are encouraged to set as true.</td>
<td>false</td>
</tr>

</tbody>
</table>
