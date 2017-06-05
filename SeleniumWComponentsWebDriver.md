SeleniumWComponentsWebDriver extends `org.openqa.selenium.WebDriver` to provide hooks for testing WComponents UIs.

<!-- TOC depthFrom:2 depthTo:4 withLinks:1 updateOnSave:0 orderedList:0 -->

- [Getting components](#getting-components)
- [Ready state](#ready-state)
- [Session handling](#session-handling)
- [Other functionality](#other-functionality)
- [Further information](#further-information)

<!-- /TOC -->

## Getting components

SeleniumWComponentsWebDriver provides a means to access specific extensions of `rg.openqa.selenium.WebElement` which provide testing hooks for specific components. For example `findWCheckBox(By)` provides a means to get a [[WCheckBox]]'s `WebElement` extension. As of v1.3 there are a few of these methods as there are few extensions. These are being extensively revised and v1.4 contains many more.

In addition to the component specific means to find elements there are overrides of `findElement(By)` and `findElements(By)` which return  [[SeleniumWComponentWebElement]](s).

## Ready state

SeleniumWComponentsWebDriver provides a means to determine if a page is "ready" for testing. This means that all [[WAjaxControl]] and [[WSubordinateControl]] interactions have completed and the full UI is loaded.

``` java
// given SeleniumWComponentsWebDriver driver:
// to force a test to wait until the page is ready:
driver.waitForPageReady();
```

Note, though, that some overridden methods may have an in-built wait for page ready. An example of this is the [[SeleniumWComponentWebElement]] override of `click()`. In these cases adding an extra wait will merely slow down your test run with no actual benefit.


## Session handling

SeleniumWComponentsWebDriver provides means to access or manipulate application sessions during tests.

- `void newSession()` creates a new session;
- `void newSession(final String url)` clears all current cookies and gets a new session at the provided URL then waits for [page ready](#ready-state);
- `boolean hasSession()` indicates if a session is available;
- `String getSessionId()` provides a handle to the current session.

## Other functionality

- `getDriver()` returns the backing WebDriver instance;
- `isOpenDialog()` indicates if a [[WDialog]] is open on screen.

From v1.4 the following methods are available to help with writing tests of labelled components. These are in addition to [[ByLabel]] and apply when the required component is a [[WLabel]] rather than the interactive control itself; they operate in a manner similar to

- `SeleniumWLabelWebElement findWLabelWithPartialText(String)` will find the first [[WLabel]] which contains the string; and
- `SeleniumWLabelWebElement findWLabelWithPartialText(String, int)` will find the `nth` [[WLabel]] which contains the string.

## Related components

- [[SeleniumWComponentWebElement]]
- [[SeleniumWComponentInputWebElement]]
- [[SeleniumGroupInputWebElement]]
- [[SeleniumCheckableGroupInputWebElement]]

## Further information

- [[Testing]]
