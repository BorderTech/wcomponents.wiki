WComponents aims to be able to create accessible rich Internet applications which meet [WCAG 2.0][WCAG] level AA accessibility guidelines and implement the guidelines of [WAI-ARIA]. We take a very serious approach to accessibility and have worked hard to make each individual component as accessible as possible. This does not mean that all applications built with WComponents will be automatically [WCAG 2.0 AA][WCAG] compliant. It is perfectly possible to create applications which do not meet even level A compliance, but it does mean Java developers start with a fighting chance.

## Contents

- [Contents](#contents)
- [What is accessibility?](#what-is-accessibility)
- [What is WCAG?](#what-is-wcag)
- [How does this effect you?](#how-does-this-effect-you)
  - [Java application developers](#java-application-developers)
  - [Front-end/theme developers](#front-endtheme-developers)
- [Related concepts](#related-concepts)
- [Further information](#further-information)

## What is accessibility?

Accessibility is a catch all descriptor for techniques of UI design and development which maximises the ability for all users to use an application. It uses a set of guidelines and techniques to reduce the barriers to using an application and is for everyone, not specifically those with a disability. It is a fundamental facet of good computer human interaction technique.

Accessibility of web based applications is mandated in many jurisdictions. In Australia web accessibility has been tested in the courts and deemed to be required under the _Disability Discrimination Act 1992_ and possibly other legislation. In addition equality of access to information, systems and the scientific, social and cultural life of the community is basic human right covered by article 27 of the [Universal Declaration of Human Rights][UDHR].

Accessibility is **not** about disability and is certainly not merely a check-list covering visual impairment. Accessible interfaces help everyone be more productive and improve the users' experience of your applications.

## What is WCAG?

The World Wide Web Consortium's (W3C) [Web Content Accessibility Guidelines][WCAG] (WCAG) are a set of guidelines for maximising accessibility of web sites and applications. These guidelines are used as a basis for determining accessibility for many statutory obligations, including those in Australia.

## How does this effect you?

### Java application developers

WComponents is used to create web applications. In Australia all content delivered over a web interface, even Intranet applications, are covered by these requirements. As a JAVA developer the accessibility requirements may be somewhat removed from you. WComponents tries to reduce the need for a detailed knowledge of web development techniques and requirements but cannot completely divorce you from making your applications accessible.

### Front-end/theme developers

All front end code must result in a component which can be deemed to be accessible at [WCAG 2.0][WCAG] level AA. Any new components or changes to existing components must be able to demonstrate that they **do not** trigger **any** failure techniques and can be shown to be in accordance with the sufficient techniques for level AA.

This means (but is not limited to):

- all rendered HTML **must** be in accordance with the [specification][html] (by default we use HTML5 and the _only_ specification is that of the [WHATWG][html]);
- all components must be operable without a mouse/pointing device and keyboard mappings should comply with [WAI-ARIA authoring practices][auth] where available;
- all informative content must be able to be correctly interpreted by a screen reader and braille display;
- all animations must be able to be stopped by the user if they repeat more than three times; and
- all timed events must provide a mechanism by which the user may extend the time allowed for completion in accordance with the limitations explicit in the [WCAG 2.0 guidelines][WCAG].

## Related concepts

- [[Using access keys]]
- [[Unlabelled Inputs]]
- [[Ajax modes]]

## Further information

- [WCAG 2.0][WCAG]
- [WAI-ARIA]
- [Open Ajax Alliance discussion of accessibility][oaa]

[WCAG]: https://www.w3.org/TR/WCAG20/
[WAI-ARIA]: https://www.w3.org/TR/wai-aria/
[UDHR]: http://www.un.org/en/documents/udhr/
[html]: https://html.spec.whatwg.org/multipage/
[auth]: https://www.w3.org/TR/wai-aria-practices/
[oaa]: http://www.openajax.org/member/wiki/Accessibility
