WComponents sets the HTTP Header X-Frame-Options to the value SAMEORIGIN. This is to alleviate the potential for clickjacking. This header is set in the method `com.github.bordertech.wcomponents.servlet.HttpServletHelper.addGenericHeaders(UIContext, WComponent)` ([addGenericHeaders]).

If you have a need to change this header (to `DENY`, `ALLOW-FROM` or to remove it) then this method can be overridden. This could be done, for example in an implementation of [[WServlet]].

## More Information

- [X-Frame-Options on MDN][mdn]
- [RFC 7034]

<!-- external links -->
[addGenericHeaders]: http://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/servlet/HttpServletHelper.html#addGenericHeaders-com.github.bordertech.wcomponents.UIContext-com.github.bordertech.wcomponents.WComponent-
[mdn]: https://developer.mozilla.org/en-US/docs/Web/HTTP/X-Frame-Options
[RFC 7034]: https://tools.ietf.org/html/rfc7034
