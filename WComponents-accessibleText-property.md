The `accessibleText` property is an optional piece of text which can be used to provide an
'accessible' label which is not visible in the UI. This is done using the
[`aria-label`](https://www.w3.org/TR/wai-aria/states_and_properties#aria-label) attribute.

## Accessibility

Some [[form control components|WComponent form controls]] _may_ be able to use a `accessibleText`
instead of a label if it is **impossible** to place a [[WLabel]] into the UI. If this is the case it
will be noted in the documentation for each individual WComponent.

Use of `accessibleText` is _controversial_ as it may be seen to discriminate against some users. The
`accessibleText` property is output as the [`aria-label`](https://www.w3.org/TR/wai-aria/states_and_properties#aria-label)
attribute on the input control. This attribute is not exposed to many users and is not fully
supported by assistive technologies. If the `accessibleText` property is used the purpose of the
control must be apparent to users without access to this attribute.

In some circumstances it _may_ be more appropriate to use the
[[`toolTip` property|WComponents toolTip property]] (see [H65](https://www.w3.org/TR/WCAG20-TECHS/H65.html))
and it is **almost always** better to label a form control with a [[WLabel]].

As a general rule of thumb the `accessibleText` property _should not_ contain information vital to
the understanding of the function or use of a control. It should, rather, be used to provide
additional context to users who may have trouble determining all aspects of the function by sight.

## Setting accessibleText

``` java
WTextField givenNameField = new WTextField();
// The accessibleText property can give context to the field.
givenNameField.setAccessibleText("Enter your given name as it appears on your birth certificate.");
```

## Further information

- [[Accessibility]]
- [[WLabel]]
- [[WFieldLayout]]
- [[WComponent form controls]]
- [[WComponents toolTip property]]
- [`aria-label`](https://www.w3.org/TR/wai-aria/states_and_properties#aria-label)
- [H65: Using the title attribute to identify form controls when the label element cannot be used](https://www.w3.org/TR/WCAG20-TECHS/H65.html)
- [[List of WComponents]]
