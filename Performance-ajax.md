# Improving performance with AJAX and data caching

WComponents assumes the worst case for user interactions where actions are involved, and will, by default, perform a
round-trip to the server and replace the entire page. Many WComponents support smarter modes of operation, and there is
additional support to let applications mark different areas of their UI for dynamic updates using AJAX.

## Component operating modes

Many components, such as WCollapsible, WTabset, and WTable, natively support different operating modes. These
features can be used to tune the performance of the user interface to particular use cases, without the need to alter
any application logic.

``` java
public static enum CollapsibleMode {
   SERVER, LAZY, CLIENT, DYNAMIC, EAGER
};

public void setMode(final CollapsibleMode mode)
```

Each mode has its own performance implications, so developers should determine which operating mode to use on a
case-by-case basis.

### "Server" mode

This is the default mode for many WComponents. In this mode, any interaction which requires an update to the UI structure
will involve a complete round-trip to the server, which refreshes the entire UI on the client. This mode should only be
used when actions have unknown side-effects, or when using a theme written for a client which only supports basic
functions.

Components which conditionally hide content, such as Tabs and Collapsibles, will not render any of their content unless
they are currently "open". This results in the smallest bandwidth requirement and only one server interaction when
accessing a single page, but at the significant expense of the total bandwidth requirement as the user progresses
through the application.

Whilst this is the default mode for some components it is almost always the wrong mode. It should be avoided because it has terrible usability and will almost always make using the application slower and less satisfying for users.

### "Client" mode

The client-side mode is basically the opposite of server mode. In this mode, as much content is rendered to the client
as is possible after each server interaction. User actions such as switching tabs or using table pagination occur
client-side, with no server involvement at all. This mode results in the largest initial page size but will not require
any further interaction with the server as the user interacts with controls.

### "Dynamic" mode

The dynamic mode uses AJAX to fetch data from the server each time it is accessed. The initial behaviour after a
round-trip is the same as for the server mode, where only visible content is rendered. After the page has loaded, data
is fetched asynchronously if and when required, and only the relevant sections of the interface are replaced by the server response. The
dynamic mode can be used as a direct replacement for the server mode, where the developer knows ahead of time which
sections of the UI will be updated when an action occurs.

Note that a new AJAX request is made every time a component in dynamic mode is accessed. This is useful when, for example, the most
current version of content should be displayed to the user inside a WTab.

### "Lazy" mode

The lazy AJAX mode is similar to the dynamic mode but will only fetch the content via AJAX once when the content is first required. Lazy mode is more
efficient than the dynamic mode when the content does not need to be updated until the next round-trip occurs.

## "Eager" mode

The eager AJAX mode acts like the client-side mode, except that the content is not sent to the client with the main
request payload. Content that is marked as being eager is fetched by the client via AJAX immediately after the main
request completes.

The eager mode is useful to improve the perceived performance of the application when there data for a section of the UI
which takes significantly longer to load than the rest of the UI. The main UI can be sent to the client immediately, and
the slow content will be loaded in asynchronously.

## Updating arbitrary UI areas using AJAX

In addition to the AJAX modes provided by individual components, it is possible to update arbitrary sections of the UI
when the user interacts with certain components. The simplest method for providing AJAX updates is to use set the AJAX
target on a WButton:

``` java
public void setAjaxTarget(AjaxTarget ajaxTarget)
```

When a button having an AJAX target is clicked, an AJAX request is made to the server rather than a round-trip. The
server response will only contain an update for the branch of the UI which starts at the target component. This leads
directly to the two most important points which developers need to be aware of when using AJAX.

1. All AJAX targets need to be explicitly stated. Care must be taken when using AJAX, as the state of components on the
client is not automatically updated. Only components which are an AJAX target, or are a descendant of an AJAX target,
will be updated by AJAX.
2.  Targeted components must already be known to the client. The client themes can only update components which they
already know about. This effectively limits an AJAX target to be a component which was previously visible, and is
identifiable on the client.

It is possible to use other input components as AJAX triggers, and update multiple sections of the UI using the
WAjaxControl component. The following code snippet shows how to set up an WAjaxControl which updates multiple components
when a button is pressed.

``` java
final WTextField myTextField = new WTextField();
add(myTextField);

final WText myText = new WText();
WPanel myPanel = new WPanel();
myPanel.add(myText);
add(myPanel);

WButton myButton = new WButton("AJAX button");
add(myButton);

WAjaxControl ajaxControl = new WAjaxControl(myButton,
                            new AjaxTarget[]{myPanel, myTextField});

add(ajaxControl);

myButton.setAction(new Action() {
   public void execute(final ActionEvent event) {
      String message = "Updated at " + new Date();
      myText.setText(message);
      myTextField.setText(message);
   }
});
```

## Data lists

 Complex user interfaces may have lists which contain hundreds of items. Furthermore, these lists may be repeated
within a single section of the interface. For example, an application may contain drop-down lists for the user to
select their:

* country of birth
* current country of residence
* previous countries where they resided
* citizenships
* passport country
* etc.

These large/repeated lists may account for the bulk of XML and will waste a lot of network bandwidth. They also cause
performance problems in some older browsers. WComponents provides a mechanism to cache these large data
sets on the client to improve application performance. Rather than repeating the data in the XML payload, only a data
identifier is sent. The data is then retrieved from the server once, via an AJAX request, and then cached on the client
for as long as the client's cache allows. The feature is enabled by default, but applications must have lists which
source their items from cacheable look-up tables.

All of the list-type components support reading their options look-up table. For example, the WDropdown component offers
a constructor which takes in a table identifier. The table identifier has no special meaning to WComponents, and is used
by the application to retrieve the data for the drop-down using an implementation of the LookupTable interface.

The requirements for a client-side cacheable list are therefore:

1. A list component, e.g. WDropdown must be created by passing in a table identifier.
2. Applications must have a class which implements the LookupTable interface. The class must be public and have a public
no-args constructor.
3. The configuration parameter `bordertech.wcomponents.factory.impl.com.github.bordertech.wcomponents.util.LookupTable`
must be set to the fully qualified name of the class in #2.
4. The theme in use must support client-side caching. Note: When using a theme which does not support client-side
caching, developers can globally turn off caching by setting the configuration parameter
`bordertech.wcomponents.dataListCaching.enabled` to `false` instead of modifying application code.

### Implementing a LookupTable

Only one LookupTable implementation is used per application, and is determined by the configuration parameter
`bordertech.wcomponents.factory.impl.com.github.bordertech.wcomponents.util.LookupTable`. There is no default
implementation of this interface, but the ExampleLookupTable class in the WComponents examples contains an example
implementation which caches certain tables on the client.

When writing a LookupTable implementation, the following methods are responsible for retrieving and interpreting table
data:

``` java
List<Object> getTable(Object table);
String getCode(Object entry);
String getDescription(Object entry);
```

The `getTable` method is called by WComponents to retrieve the contents of a table given a table identifier. The
identifier is the same object which is passed as the "lookupTable" parameter into the constructor for the list
components. The returned lists must contain one object per option in the list, but the objects do not have to be of any
specific object type.

The `getCode` and getDescription methods are used by WComponents to translate objects returned in the lists from `getTable`
into a format which is usable by the client. The description is the textual information which is presented to the user
and the code can be used to control the values which are sent between the client and server.

For a given table to cacheable on the client, the following methods must return non-null values:

``` java
String getCacheKeyForTable(Object table);
List<Object> getTableForCacheKey(String key);
```

The `getCacheKey` method is responsible for serializing the table identifier into a compact format suitable for passing
between the client and server. Themes will cache data sets on the client for as long as the client-side cache allows
and there is no way to invalidate the client-side cache. Developers are therefore strongly encouraged to include
versioning information in the cache key, to avoid serving up stale data when the lists change.

The `getCachedTable` method is called to retrieve a table based on its cache key. Applications may wish to just
deserialize the key and delegate to the `getTable` method.
