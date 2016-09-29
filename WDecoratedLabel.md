WDecoratedLabel is a labeling component for a number of other WComponents but may also be used as a stand-alone component. It contains one to three sub components. The styling and relationship of these sub components is determined by the parent WComponent.

<!-- TOC depthFrom:2 depthTo:3 withLinks:1 updateOnSave:0 orderedList:0 -->

- [HTML output and restrictions](#html-output-and-restrictions)
- [Structure of WDecoratedLabel](#structure-of-wdecoratedlabel)
- [WComponents with WDecoratedLabel as a labeling component:](#wcomponents-with-wdecoratedlabel-as-a-labeling-component)
- [Specifying WDecoratedLabel](#specifying-wdecoratedlabel)
- [The hidden property](#the-hidden-property)
	- [Do not hide labelling elements](#do-not-hide-labelling-elements)
- [Further information](#further-information)

<!-- /TOC -->

## Structure of WDecoratedLabel
A WDecoratedLabel consists of 1 to 3 sections. Each of these is output as the same HTML element as the WDecoratedLabel. There is always a labelBody child element. There may be one or both of a labelHead and/or labelTail child elements. The labelHead is output before the labelBody. The labelTail is output after the labelBody. Within a single WDecoratedLabel the elements will render inline within the content box of the WDecoratedLabel.

## WComponents with WDecoratedLabel as a labeling component:
The following WComponents have a WComponent as a label element. In most cases WDecoratedLabel outputs a HTML span Element since the content model of the owner is phrasing contents. Any deviation from this is noted:

  - [[WCollapsible]];
  - [[WFieldSet]];
  - [[WFigure]];
  - [[WHeading]];
  - [[WMenuItem]] the WDecoratedLabel must not include [[interactive content|WComponent content models#interactive-components]] if the [[WMenuItem]] has either its `url` property set or its `submit` property set to `true`;
  - [[WSection]] the WDecoratedLabel outputs a heading element. The labelHead and labelTail output div elements and may contain any other WComponent appropriate to a heading, the labelBody outputs a HTML h1 element and must contain only text or WComponents which output phrasing content and which are appropriate to a heading.
  - [[WSubMenu]] the WDecoratedLabel is placed inside a button element and must not include [[interactive content|WComponent content models#interactive-components]];
  - [[WTab]] the WDecoratedLabel ought not include [[interactive content|WComponent content models#interactive-components]];
  - The column headings of a [[WTable]] the WDecoratedLabel outputs a HTML div element which is a flow element and may contain any other WComponent appropriate to a column heading;

## Specifying WDecoratedLabel
It is normally not necessary to explicitly specify a WDecoratedLabel since it is a required child component of other WComponents as listed above. It is merely necessary to specify the content of the WDecoratedLabel.

## HTML output and restrictions
It is expected that WDecoratedLabel would be able to exist inline within the content box or within the content model of the owning WComponent. This has significant implications on the content categories which WDecoratedLabel may render and, therefore, the content model of the output HMTL.

As a stand-alone component WDecoratedLabel outputs a HTML span element and is limited to containing [[WComponents which output phrasing content|WComponent content models]].

## The hidden property
A WDecoratedLabel may be hidden on page load. When hidden the WDecoratedLabel is not available to any compliant user agent. It is present in the source and is not obscured in any way. This property is determined by a [[WSubordinateControl]]. When a WDecoratedLabel is hidden all of its content is hidden.

### Do not hide labelling elements
If the WDecoratedLabel is a labelling component of another WComponent (listed above) then it should not be hidden independently of the containing component. If one specifies a WDecoratedLabel be hidden when it is the labelling element of another WComponent the application may not be accessible to all users.

## Further information
  - [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WDecoratedLabel.html);
  - [SchemaDoc](http://bordertech.github.io/wcomponents/schema/decoratedLabel_xsd.html);
  - [[List of WComponents]].
