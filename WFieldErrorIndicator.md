WFieldErrorIndicator is a component for providing an error message to a user with respect to a particular UI artefact. WFieldErrorIndicator is not required for [[data-input fields|WComponent form controls]] and [[WFieldSet]] as these control their own error messaging. A historical quirk has resulted in a WFieldErrorIndicator being added to all [[WField]] components.

WFieldErrorIndicator should be placed after any contruct where validation is based on a compound of components where each individual component cannot or is not in an error state. For example it could be placed after a WTable if some aspect of input from the table is not in a valid state.

The error comprises one or more [[WMessages]] or [[WValidationErrors]].

## Related components

- [[WFieldWarningIndicator]]
- [[WMessageBox]]
- [[WMessages]]
- [[WValidationErrors]]

## Further information

- [JavaDoc];
- [[List of WComponents]].

<!-- external links -->
[JavaDoc]: https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WFieldErrorIndicator.html
