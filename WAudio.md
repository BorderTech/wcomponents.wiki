WAudio is a component for creating audio output controls.
<!-- TOC depthFrom:2 depthTo:4 withLinks:1 updateOnSave:0 orderedList:0 -->

- [Accessibility](#accessibility)
- [HTML output](#html-output)
	- [Legacy support](#legacy-support)
	- [Screen shot of a typical use](#screen-shot-of-a-typical-use)
- [UI-related Properties](#ui-related-properties)
	- [The autoplay property](#the-autoplay-property)
	- [The loop property](#the-loop-property)
	- [The toolTip property](#the-tooltip-property)
- [Related Components](#related-components)
- [Further information](#further-information)

<!-- /TOC -->
## Accessibility
Every use of WAudio **must** comply with the requirements outlined in [Media Accessibility User Requirements](https://www.w3.org/TR/media-accessibility-reqs/). The WCAG quick references pertinent to WAudio can be found at
[Guideline 1.2](https://www.w3.org/WAI/WCAG20/quickref/?showtechniques=123#media-equiv), [Guideline 1.4.2](https://www.w3.org/WAI/WCAG20/quickref/?showtechniques=123%2C133#visual-audio-contrast-dis-audio) and [Guideline 1.4.7](https://www.w3.org/WAI/WCAG20/quickref/?showtechniques=123%2C133&techniques=advisory#visual-audio-contrast-noaudio).

## HTML output

WAudio is based on a [HTML audio element](https://html.spec.whatwg.org/multipage/embedded-content.html#the-audio-element). This is embedded content and is, in itself, phrasing content. However, it may be converted to, or be wrapped in, other components depending upon the user agent and the audio media.

For all design purposes you should assume that WAudio includes non-phrasing content and interactive controls.

### Legacy support

WAudio will output links to source (and track if provided) files in any user agent which is unable to play any of the audio provided.

### Screen shot of a typical use

![Screen shot of an audio element in Chrome 33](img/WAudio.png)

## UI-related Properties

### The autoplay property

When set true this property will cause the audio to play automatically in supported browsers. Use of this setting is discouraged as it may conflict with [WCAG guideline 1.4.2](https://www.w3.org/WAI/WCAG20/quickref/?showtechniques=123%2C133&techniques=advisory#visual-audio-contrast-dis-audio). It is recommended that audio clips be played _only_ on user request as outlined in [G171](http://www.w3.org/TR/2012/NOTE-WCAG20-TECHS-20120103/G171). Some common user agents which support native audio players disable autoplay.

### The loop property

This is a Boolean property which if true will cause the audio to automatically restart once it finishes. This defaults to false and should generally be left there. This property should _never_ be specified; it is in the API for completeness and is under review.

### The toolTip property

See [[toolTip|WComponents toolTip property]].

## Related Components
* [[WVideo]]

## Further information

* [Media Accessibility User Requirements](https://www.w3.org/TR/media-accessibility-reqs/);
* [WCAG guideline 1.2](https://www.w3.org/WAI/WCAG20/quickref/?showtechniques=123#media-equiv);
* [WCAG guideline 1.4.2](https://www.w3.org/WAI/WCAG20/quickref/?showtechniques=123%2C133&techniques=advisory#visual-audio-contrast-dis-audio);
* [Understanding 1.4.2](https://www.w3.org/TR/UNDERSTANDING-WCAG20/visual-audio-contrast-dis-audio.html);
* [WCAG guideline 1.4.7](https://www.w3.org/WAI/WCAG20/quickref/?showtechniques=123%2C133&techniques=advisory#visual-audio-contrast-noaudio);
* [Understanding 1.4.7](https://www.w3.org/TR/UNDERSTANDING-WCAG20/visual-audio-contrast-noaudio.html);
* [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WAudio.html);
* [JSDoc](https://bordertech.github.io/wcomponents/jsdoc/module-wc_ui_mediaplayer.html) (media player with legacy support);
* [SchemaDoc](https://bordertech.github.io/wcomponents/schema/audio_xsd.html);
* [HTML Specification](https://html.spec.whatwg.org/multipage/embedded-content.html#the-audio-element);
* [[List of WComponents]].
