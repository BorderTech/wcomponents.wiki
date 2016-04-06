WVideo is a component used to add an video player component to an application.


## Accessibility
Every use of WVideo **must** comply with the requirements outlined in [Media Accessibility User Requirements](https://www.w3.org/TR/media-accessibility-reqs/).

The WCAG quick references pertinent to WVideo can be found at [Guideline 1.2](https://www.w3.org/WAI/WCAG20/quickref/?showtechniques=123#media-equiv) and if the video contains audio then those guidelines which pertain to audio content also apply. These are linked from the above document and are included in the documentation of [[WAudio]].

## HTML output

WVideo is based on a [HTML video element](https://html.spec.whatwg.org/multipage/embedded-content.html#the-video-element). This is embedded content and is, in itself, phrasing content. However, it may be converted to, or be wrapped in, other components depending upon the user agent and the video media. For all design purposes you should assume that WVideo includes non-phrasing content and interactive controls.

### Screen shot of a typical use

![Screen shot of a video element in Chrome on OS X](img/WVideo.png)

## Captioning and transcripts

Pre-recorded vido _should_ include an alternative as outlined in [Guideline 1.2.1](https://www.w3.org/WAI/WCAG20/quickref/?showtechniques=123%2C133%2C122&currentsidebar=%23col_overview&levels=aaa&technologies=pdf%2Cflash%2Csl&techniques=advisory#media-equiv-av-only-alt)
> Either an alternative for time-based media or an audio track is provided that presents equivalent information for prerecorded video-only content.

Where such a video includes an audio transcription or track then this track must comply with the accessibility requirements for audio which are described in the documentation for [[WAudio]].

Captions and/or transcripts **must** be provided for pre-recorded video (with limited exceptions) to meet [WCAG guidelines 1.2](https://www.w3.org/WAI/WCAG20/quickref/?showtechniques=123#media-equiv). WVideo supports closed captioning of pre-recorded video using WebVTT format captions. The following types of closed captioning are all independently available for any given video:

* Subtitles;
* Captions; and
* Descriptions.

For more information about the different closed caption track types (and the chapters track which is also supported) see
the [HTML track element](https://html.spec.whatwg.org/multipage/embedded-content.html#the-track-element).

The implementation of the TRACK element is user-agent dependent.

## Video files

A WVideo component may be provided with a list of video files of the same video in different formats. This allows each user agent to attempt to find a format it is able to play. Some video formats are more conducive to playing than others and some may not be able to be played at all.

### Recommended formats

It is strongly recommended that each piece of embedded video be provided in each of:

* mp4 (H264) format
* ogv format
* webm format

All of the recommended formats will have issues in one or more user agents and at least two should be present, preferably MP4/264 and one other.

### Formats to avoid

It is strongly recommended that the following video formats not be used at all:

* wmv format may not be playable, is not supported by many native players;
* avi will not play in most current user agents, is not optimised for network delivery and should not be used;
* quicktime: will not play in most current native players; it may play on OX-S and iOS devices under some circumstances;
* flv will not play on iOS and support is being dropped by most major browsers.

## UI Properties

The following are the properties of WVideo which are available for manipulation within an application and which have a UI or interaction consequence.

### The preload property

This property determines what aspects of the media, if any, should be loaded before the user interacts with the media. Determining the best setting for this property is strongly bound to use cases for the media. For example on a media based site one would expect the main purpose of the visit is to play the media and preload would be `AUTO`; whereas if the use of the media is likely to be limited then it may be more appropriate to use `NONE` to prevent unnecessary use of the user's network connection.

This is an optional property and if not set will default to `AUTO`.

Available values for this property are:

* NONE: nothing is loaded until the user interacts with the media, for example by pressing play. This will cause delay in the initial playing of the media but is the most efficient use of network resources.
* METADATA: only the media meta data is loaded. This will provide an accurate indication of the duration of the media and load chapters and closed caption tracks (if available) but will not speed up initial play by any perceptible amount except on very slow connections.
* AUTO: the user agent determines what should be preloaded. The video will be able to play as soon as enough of the media file has pre-loaded to allow commencement.

### The poster property

This property is a URL which points to a static image representative of the video. If not set the video player will be black until the first frame is loaded.

### The alt property

This is used as a text alternative to the poster property and **must** be set if the poster property is set.

### The width property

Sets the width of the video player in pixels.

### The height property

Sets the height of the video player in pixels.

### The autoplay property

When set true this property will cause the video to play automatically in supported browsers. Use of this setting is discouraged as it may conflict with [WCAG guideline 1.4.2](https://www.w3.org/WAI/WCAG20/quickref/?showtechniques=123%2C133&techniques=advisory#visual-audio-contrast-dis-audio). It is recommended that clips containing audio be played _only_ on user request as outlined in [G171](http://www.w3.org/TR/2012/NOTE-WCAG20-TECHS-20120103/G171). Some common user agents which support native video players disable autoplay.

### The loop property

This is a Boolean property which if true will cause the video to automatically restart once it finishes. This defaults to false and should generally be left there. This property **should never be specified** and is in the API for completeness.

### The muted property

This is a Boolean property which if set true will cause the media to initially be muted. The default is false and should generally be left in that state. This property is not supported if the controls property is set to `NONE` or `PLAY_PAUSE` since there will be no way for the user to "unmute" the component.


### The toolTip property

See [[toolTip|WComponents toolTip property]]. This property _must never_ be used as a replacement for adequate captions.

## Chapters

If the video media is able to be divided into chapters then these chapters may be exposed to the media player, and hence the user, by creating a WebVTT format chapter document and delivering it as a [chapters track](https://html.spec.whatwg.org/multipage/embedded-content.html#the-track-element).

## Related Components
* [[WAudio]]

## Further information


* [Media Accessibility User Requirements](https://www.w3.org/TR/media-accessibility-reqs/);
* [WCAG guideline 1.2](https://www.w3.org/WAI/WCAG20/quickref/?showtechniques=123#media-equiv);
* [WCAG guideline 1.4.2](https://www.w3.org/WAI/WCAG20/quickref/?showtechniques=123%2C133&techniques=advisory#visual-audio-contrast-dis-audio);
* [Understanding 1.4.2](https://www.w3.org/TR/UNDERSTANDING-WCAG20/visual-audio-contrast-dis-audio.html);
* [WCAG guideline 1.4.7](https://www.w3.org/WAI/WCAG20/quickref/?showtechniques=123%2C133&techniques=advisory#visual-audio-contrast-noaudio);
* [Understanding 1.4.7](https://www.w3.org/TR/UNDERSTANDING-WCAG20/visual-audio-contrast-noaudio.html);
* [JavaDoc](https://bordertech.github.io/wcomponents/apidocs/com/github/bordertech/wcomponents/WViseo.html);
* [SchemaDoc](https://bordertech.github.io/wcomponents/schema/video_xsd.html);
* [HTML Specification](https://html.spec.whatwg.org/multipage/embedded-content.html#the-video-element);
* [[List of WComponents]].
