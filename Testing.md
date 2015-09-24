# Automated testing

Application code up to and including WComponents Actions is relatively easy to test in stand-alone JUnit tests if it is
implemented in a modular fashion. UI code is harder to test as it includes significant amounts of non-java code (XSLT,
CSS & JavaScript) and which is dependent on web browser behaviour.

The WComponents API includes a test harness which can be used to run a WComponents UI and run tests in a web browser
using the Selenium web testing framework. The test harness is included and can be run from within an IDE or as part of
the build process (currently only on MS Windows hosts).

The WComponentSeleniumTestCase should be used as the base for all your JUnit UI test cases. It provides all the set-up
functions necessary to run a Servlet container and obtain a browser for testing. A minimal implementation is shown
below.

``` java
public class MyUi_Test extends WComponentSeleniumTestCase {
    public MyUi_Test () {
        super(new MyUi());
    }

    @Test
    public void testSomething() {
        // Launch the web browser to the LDE
        WebDriver driver = getDriver();

        // your tests here
        // ...
    }
}
```

The testing approach will depend on the application being tested. Note that you are not limited to only testing server-
or client-side functionality: you are able to interact with both simultaneously. One can (for example):

* set up the initial state of the server before launching the browser and check whether the client is in the correct
  state; then
* enter some data in the client, "Click" a button in the browser and ensure the server is in the correct state.

Note that the browser will be closed and the user session cleared out for each test method in your class. A single LDE
instance will, however, be used for all the tests in the class.

## Writing Selenium tests for WComponents

The WComponents test harness uses the Selenium 2.0 WebDriver framework. This provides a consistent API across browsers
but does have some limitations. Interactions with the client UI must be performed using a "WebElement" obtained from the
Selenium WebDriver instance.

A WebElement instance maps to a single element in the browser's DOM. The WebElement interface provides a standard set of
methods no matter what the underlying DOM element is and it is left to the developer to use these correctly: it does not
make sense to call `setSelected()` on a text node, for example.

The WComponentSeleniumTestCase provides additional helper methods which create locators for finding WebElements based on
WComponents. Refer to the javadoc for the `byWComponentPath(String)` and `byWComponent(WComponent)` methods for more
detail.

It is strongly suggested to use the WComponents locators for finding web elements rather than using the Selenium XPath
locator to directly query the HTML DOM. The reason for this is that WComponents render XML which is transformed into
HTML on the client. The XSLT for this may change at any point in time, and may vary between different themes or
browsers. For example, a WButton may be transformed into a `<input type="/submit|button|image/" ...>` for some browsers
and `<button ...>` in other browsers. In some circumstances you may be forced to use a combination of WComponents and
XPath locators. For example: the WMultiSelectPair is a single WComponent but creates multiple lists, buttons and text
on the client.

An example test case implementation has been provided with the test library:
`com.github.bordertech.wcomponents.test.example.ExampleSeleniumTest`.

## Performance considerations

Starting and stopping the LDE can be a (relatively) expensive process. In order to speed up unit test suites you are
able to have a single instance of the LDE used for the entire suite. To use this feature add BeforeClass/AfterClass
setup methods as shown below:

``` java
@RunWith(Suite.class)
@Suite.SuiteClasses ({
    MyFirstTest.class,
    MySecondTest.class
    // ... etc.
})

public class MyWComponent_Suite {
    @BeforeClass
    public static void startLde() {
        SeleniumTestSetup.startLde();
    }

    @AfterClass
    public static void stopLde() {
        SeleniumTestSetup.stopLde();
    }
}
```

## Running tests against multiple browsers

The WComponents testing API allows tests to be run using multiple browsers. The only code modification necessary is the
addition of a "RunWith" annotation to the test class, as shown in the following code snippet.

``` java
@RunWith(MultiBrowserRunner.class)
public class MyUi_Test extends WComponentSeleniumTestCase {
    // your test code here
}
```

Three browsers are currently supported. The configuration parameter `bordertech.wcomponents.test.selenium.browsers`
controls which browsers will be used to run the tests. Possible values for this parameter are:

* "iexplore" for Internet Explorer (running on Windows platforms only);
* "firefox" for Mozilla Firefox; or
* "chrome" for Google chrome.

To run the tests in all three browsers use the following setting:

```
bordertech.wcomponents.test.selenium.browsers=iexplore,firefox,chrome
```

To speed up the tests you may wish to run the browsers in parallel by setting the configuration parameter
`bordertech.wcomponents.test.selenium.runParallel` to `true`. Note that the current version of Selenium seems to
have problems interacting with obscured elements when there are multiple browsers being run.
