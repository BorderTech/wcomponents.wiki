WAudio is a component for creating audio output controls.

<!-- TOC depthFrom:2 depthTo:4 withLinks:1 updateOnSave:0 orderedList:0 -->

- [Why use WAudio](#why-use-waudio)
  - [When not to use](#when-not-to-use)
- [Creating WAudio](#creating-waudio)
  - [Adding sources](#adding-sources)
- [Accessibility](#accessibility)
  - [Audio controls](#audio-controls)
  - [Autoplay](#autoplay)
  - [Looping](#looping)
  - [Setting a toolTip](#setting-a-tooltip)
- [Usability](#usability)
  - [Recommended formats](#recommended-formats)
- [Appearance](#appearance)
  - [Customising based on HTML class](#customising-based-on-html-class)
- [Hiding](#hiding)
- [HTML output](#html-output)
  - [Legacy support](#legacy-support)
- [Audio streams](#audio-streams)
- [Related Components](#related-components)
- [Further information](#further-information)

<!-- /TOC -->

## Why use WAudio

The sole use-case for WAudio is to present the user with an audio player. It is **not guaranteed** that the user will be able to play **any** audio source provided by the audio player or that the user agent will even provide a means to play an audio file.

### When not to use

WAudio should never be used as the sole mechanism to deliver a piece of content to the user. Any audio which contains meaningful content **must** be accompanied by a text transcript or captioning mechanism which is able to be consumed by any user who cannot easily consume the audio content: see [below](#accessibility).

## Creating WAudio

WAudio has four constructors. The default constructor create a WAudio component with no related audio files.

``` java
WAudio au = new WAudio();
```

Other constructors allow addition of one or more audio sources as an [Audio stream](#audio-streams), a String resource or an array of [Audio streams](#audio-streams).

``` java
// Assume Audio stream `aStream`
WAudio au = new WAudio(aStream);

// or with an array of Audio streams
Audio[] audStreamArray = {aStream_1, aStream_2 /* etc */};
au = new WAudio(audStreamArray);

// or a reference to a resource on the classpath
au = new WAudio("/path/to/resource/file.mp3");
```

### Adding sources

Audio sources may be added using a specific constructor as shown above or by a setter accepting an [Audio stream](#audio-streams) or an array of [Audio streams](#audio-streams).

``` java
// with WAudio `au` and Audio stream `stream`
au.setAudio(stream);
// or similarly with an array of streams.
```

## Accessibility

Every use of WAudio **must** comply with the requirements outlined in [Media Accessibility User Requirements](https://www.w3.org/TR/media-accessibility-reqs/). The WCAG quick references pertinent to WAudio can be found at [Guideline 1.2](https://www.w3.org/WAI/WCAG20/quickref/?showtechniques=123#media-equiv), [Guideline 1.4.2](https://www.w3.org/WAI/WCAG20/quickref/?showtechniques=123%2C133#visual-audio-contrast-dis-audio) and [Guideline 1.4.7](https://www.w3.org/WAI/WCAG20/quickref/?showtechniques=123%2C133&techniques=advisory#visual-audio-contrast-noaudio).

It is recommended that a WAudio and links to its text equivalent be encapsulated in a semantic wrapper such as a [[WFigure]].

### Audio controls

The controls presented to the user are determined by the user agent. The [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WAudio.html) for WAudio indicates that there is a Controls enum which may be used to modify these controls but that is no longer supported in the theme as it does not allow full unconditional conformance with accessibility guidelines.

### Autoplay

The `autoplay` property, when set `true`, will cause the audio to play automatically in supported browsers. Use of this setting is discouraged as it may conflict with [WCAG guideline 1.4.2](https://www.w3.org/WAI/WCAG20/quickref/?showtechniques=123%2C133&techniques=advisory#visual-audio-contrast-dis-audio). It is recommended that audio clips be played _only_ on user request as outlined in [G171](http://www.w3.org/TR/2012/NOTE-WCAG20-TECHS-20120103/G171). Some common user agents which support native audio players disable autoplay or provide a user setting to prevent autoplay.

``` java
// with WAudio `au`
au.setAutoplay(true);
```

### Looping

A WAudio may be set to loop, i.e. automatically restart once play finishes. This defaults to false and should generally be left there. This property should _never_ be specified; it is in the API for completeness and is under review.

### Setting a toolTip

See [[toolTip|WComponents toolTip property]]. The toolTip applied to WAudio is applied to the `span` wrapper of the audio element.

``` java
// given WAudio `au`
// to set the toolTip
au.setToolTip("this is a toolTip");
```

## Usability

It is generally good practice to provide a choice of [Audio streams](#audio-streams) to WAudio as different browsers have different levels of support for certain file types, though it should be noted that browser support for audio tracks is sparse. It is recommended that the current HTML specification and some form of browser support chart be consulted to determine appropriate types of audio file.

### Recommended formats

It is difficult to recommend an audio file format for all use-cases but `.aac` (Advanced Audio Coding) is quite well supported except for Firefox.

It is **suggested** that `.wma` and `.wav` files are **never** used as an audio source for WAudio,

## Appearance

The appearance of the [HTML audio element](https://html.spec.whatwg.org/multipage/embedded-content.html#the-audio-element) is entirely user-agent and platform dependant. The illustration below is from Chrome 33 (probably on OS X):

![Screen shot of an audio element in Chrome 33](img/WAudio.png)

When no supplied audio format is able to be played the component will output a simple list of links to each of the supplied sources so that the user may choose to download the audio to play in an external application.

### Customising based on HTML class

WAudio may have one or more values to be added to the component's wrapper element. This can be used for fine-grain styling of specific components but should be used with care.

For more information see [[WComponents HTML class property]].

## Hiding

A WAudio may be hidden on page load. When hidden the WAudio is not available to any compliant user agent. It is present in the source and is not obscured in any way. This property is determined by a [[WSubordinateControl]].

## HTML output

WAudio is based on a [HTML audio element](https://html.spec.whatwg.org/multipage/embedded-content.html#the-audio-element). This is embedded content and is, in itself, phrasing content. However, it may be
converted to, or be wrapped in, other components depending upon the user agent and the audio media.

For all design purposes you should assume that WAudio includes non-phrasing content and interactive controls.

### Legacy support

WAudio will output links to source (and track if provided) files in any user agent which is unable to play any of the audio provided. No attempt will be made to provide an in-situ audio player for browsers which are not able to play the provided media.

## Audio streams

An Audio stream is an interface which represents an audio clip - see [Audio JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/Audio.html).

A common mechanism to create an Audio stream is to use [AudioResource](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/AudioResource.html).

``` java
Audio clip =  new AudioResource("/audio/aac.aac",
  "Advanced Audio Coding audio file");
```

## Related Components

- [[WVideo]]

## Further information

- [Media Accessibility User Requirements](https://www.w3.org/TR/media-accessibility-reqs/);
- [WCAG guideline 1.2](https://www.w3.org/WAI/WCAG20/quickref/?showtechniques=123#media-equiv);
- [WCAG guideline 1.4.2](https://www.w3.org/WAI/WCAG20/quickref/?showtechniques=123%2C133&techniques=advisory#visual-audio-contrast-dis-audio);
- [Understanding 1.4.2](https://www.w3.org/TR/UNDERSTANDING-WCAG20/visual-audio-contrast-dis-audio.html);
- [WCAG guideline 1.4.7](https://www.w3.org/WAI/WCAG20/quickref/?showtechniques=123%2C133&techniques=advisory#visual-audio-contrast-noaudio);
- [Understanding 1.4.7](https://www.w3.org/TR/UNDERSTANDING-WCAG20/visual-audio-contrast-noaudio.html);
- [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WAudio.html);
- [HTML Specification](https://html.spec.whatwg.org/multipage/embedded-content.html#the-audio-element);
- [[List of WComponents]].
