**Note** This page is redundant as WComponents is moving away from XSLT in version 2.0.

## Why XSLT?

Because http://www.w3.org/wiki/WebComponents/ is not ready.

In the future WComponents will replace XML+XSLT with [Web Components](http://www.w3.org/wiki/WebComponents/) and use JSON for data, but at the time of writing (2015) Web Components is not finalised nor is it widely implemented in major browsers.

XML+XSLT gives much the same benefits as [Custom Elements](http://www.w3.org/TR/custom-elements/). The server can generate "UI tags" without having to concern itself about implementation details or boilerplate HTML.

## Why not JSON?

We chose XML+XSLT over JSON+? because of the question mark - the browser ships with an inbuilt language and engine for transforming XML to UI.

## Is XSLT Fast?

XSLT is blazingly fast because:

* The DOM is built and then updated with no additional repaints or reflows.
* The transformation engine is written in native code and does not need to be downloaded - it is part of the browser.

## Can I do Server Side XSLT Instead?

Yes you can. Actually WComponents will default to an inbuilt XSLT transformer and send HTML5 to the browser. You can override this inbuilt processor if you have an XSLT processing server (such as [DataPower](http://www-03.ibm.com/software/products/en/datapower-gateway) or [Apache mod-xslt](http://www.modxslt.org)) or send XML + XSLT to the client for distributed processing.

See also [issue #174](https://github.com/BorderTech/wcomponents/issues/174)
