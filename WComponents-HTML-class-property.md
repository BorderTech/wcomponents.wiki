Any WComponent which outputs a UI artefact may have a custom class applied to it.

## Setting a custom HTML class attribute

A class attribute is merely a string. The HTMLClass property may be set to a simple string ro a space separated string where each 'word' in the string will be a class added to the component instance's HTML output. Where a WComponent transforms to a complex set of nested HTML elements the class is applied to the outermost (root) element.

## Inbuilt classes

Most WComponents HTML output already contains a class attribute containing one or more values. Most commonly these are:

* the local name of the WComponent XML element (see the schema doc for these);
* if the component has a type attribute then the value of this type is often exposed as a class (eg [[WPanel]] and [[WMenu]]);
* optionally some internal use class names which commence `wc_`.

## Using custom classes

In many cases it should not be necessary to attach custom HTML classes to a WComponent. They may be useful though for implementing custom style or functionality. One common scenario is to attach a custom class property to screen level layout components to allow for effective responsive design.

### Accessibility

Wherever a custom class is used to change the design or functionality of a component it is the application designer's and developer's joint and several responsibility to ensure that the application remains accessible.


## Further information

* [[WComponents ID property]];
* [[List of WComponents]].
