In Storybook+, pages are slides (the terms "page" and "slide" are interchangeable).

Supported page types:

- [`image`](#page-type-image)
- [`image-audio`](#page-type-image-audio)
- [`bundle`](#page-type-bundle)
- [`kaltura`](#page-type-kaltura)
- [`brightcove`](#page-type-brightcove)
- [`youtube`](#page-type-youtube)
- [`video` (local)](#page-type-video)
- [`html`](#page-type-html)
- [`quiz`](Page-Type-Quiz)

## Common structure (non-quiz)

Attributes:

- `type` – page type
- `src` – file name or video ID
- `title` – slide title
- `transition` – transition effect; correspond to [Animate.css](https://animate.style/) effects and are case-sensitive
- `<note>` – optional notes (use `<note />` if none)

```xml
<page type="" src="" title="" transition="">
  <note />
</page>
```

## Page Type: `image`

Use when there is one image to display.

- Image file goes in **pages** folder.

Example:

```xml
<page type="image" src="fileName" title="An Image Page" transition="">
  <note />
</page>
```

## Page Type: `image-audio`

One image + one audio file + optional WebVTT captions.

Rules:

- Image and audio must have the **same base name**.
- The image file goes in the **pages** folder.
- The audio file goes in the **audio** folder.
- Optional captions: WebVTT file with same name as audio goes in the **audio** folder

Example:

```xml
<page type="image-audio" src="fileName" title="An Image and Audio Page" transition="">
  <note />
</page>
```

## Page Type: `bundle`

Multiple images displayed at specific times over the duration of an audio file.

Rules:

- Audio file base name matches image base name (without sequence postfix)
- Images in the **pages** folder named like:
  - `fileName-1`, `fileName-2`, `fileName-3`, ...
- Audio goes in the **audio** folder
- Optional captions: WebVTT file with same name as audio goes in the **audio** folder
- Frames specify the timecodes when to switch images
- The **first frame always starts at** 00:00 and does not need to be specified
  - `fileName-1` corresponds to that first frame

Example:

```xml
<page type="bundle" src="fileName" title="A Bundle Page" transition="">
  <frame start="00:18"></frame>
  <frame start="00:26"></frame>
  <note />
</page>
```

## Video Page Types

Video can be delivered via:

- Brightcove (`type="brightcove"`)
- Kaltura (`type="kaltura"`)
- YouTube (`type="youtube"`)
- Local file (`type="video"`)

All video page types support WebVTT captions, but how captions are provided varies by provider.

## Page Type: `brightcove`

- `src` is the Brightcove video ID
- Captions must be uploaded to Brightcove; Storybook+ requests them automatically

```xml
<page type="brightcove" src="[brightcove_video_id]" title="A Brightcove Video">
  <note />
</page>
```

## Page Type: `kaltura`

- `src` is the Kaltura entry ID
- Captions must be uploaded to Kaltura; Storybook+ requests them automatically

```xml
<page type="kaltura" src="[kaltura_entry_id]" title="A Kaltura Video">
  <note />
</page>
```

## Page Type: `youtube`

- `src` is the YouTube video ID
- Optional attribute: `defaultPlayer="false"`
  - Uses YouTube's native player interface instead of Storybook+ default player
  - YouTube full-screen cannot be disabled

Captions options:

1. **YouTube native player**: owner uploads captions to YouTube
2. **Storybook+ default player**: provide WebVTT locally in the **video** folder and named:
   - `yt-[youtube_video_id].vtt`
   - Example: video ID `a1b2c3` → `yt-a1b2c3.vtt`

```xml
<page type="youtube" src="[youtube_video_id]" title="A YouTube Video" defaultPlayer="false">
  <note />
</page>
```

## Page Type: `video`

- Video file stored locally in **video** folder
- WebVTT captions stored in **video** folder with the same name as the video file

```xml
<page type="video" src="fileName" title="A Local Video" transition="">
  <note />
</page>
```

## Page Type: `html`

Displays content from:

- Local HTML directory (in **html** folder), or
- A third-party URL

`src` can be:

- local directory name containing HTML files, OR
- a URL

Optional attribute:

- `embed="false"` opens the HTML page in a separate tab/window (only for HTML page type)
- `fullHeight="true"` sets the HTML content to the full height of the player and disabled notes/widget area

```xml
<page type="html" src="htmlDirectoryName" title="An HTML page" transition="" embed="true" fullHeight="false">
  <note />
</page>
```

### HTML + Audio

HTML pages can include an audio player via a nested self-closing `<audio />` tag.

- `src` naming follows image-audio conventions (base name)
- Captions exist for the audio player, but are disabled for HTML page type due to interactive nature and limited screen space

```xml
<page type="html" src="htmlDirectoryName" title="An HTML page with Audio" transition="">
  <audio src="slide02" />
  <note />
</page>
```

## Additional Page Type Features

These features apply to all or specific page types.

### Prevent Autoplay

Audio and video page types can include a `preventAutoplay="true"` attribute to prevent audio/video autoplay even if globally enabled.

```xml
<page type="image-audio" src="fileName" title="An Image and Audio Page" transition="">
  <note />
</page>
```

### Copy to Clipboard

All page types **except** `quiz` can include a `<copyableContent>` element to provide content that users can copy.

- When present, a button appears on the slide.
- Default button label: "Copy to Clipboard"
- Customize label with the optional `name` attribute

```xml
<page type="image-audio" src="page01" title="Page with copyable content" transition="">
  <copyableContent name="">
    <![CDATA[content to copy to clipboard]]>
  </copyableContent>
  <note />
</page>
```

Use `<![CDATA[ ... ]]>` when content includes HTML, XML reserved words, or special symbols.

### Markers

All page types (except quiz) that include audio/video can show interactive markers on the progress bar.

Behavior:

- Hover shows marker text
- Click seeks media to marker timecode

Marker coloring:

- If `color` is empty → defaults to accent color
- Set `color` to a hex code to customize

Example:

```xml
<page type="[image-audio|bundle|kaltura|youtube|video]" src="[fileName_or_id]" title="..." transition="">
  <markers>
    <marker timecode="00:10" color="">Marker 1</marker>
    <marker timecode="00:20" color="#f00">Marker 2</marker>
  </markers>
  <note />
</page>
```

### Description

A `<description>` provides an in-depth explanation of an image for accessibility/screen readers.

- Not visually displayed
- Screen-reader accessible

Supported only by:

- image
- image-audio
- bundle
- video (including Kaltura and Brightcove)

Example:

```xml
<page type="image" src="fileName" title="An Image Page" transition="">
  <note />
  <description><![CDATA[A long description describing the image...]]></description>
</page>
```

### Widget

A widget is tabbed content displayed in the notes area. Every page type except quiz can have its own set of tabs.

Example:

```xml
<page type="image-audio" src="fileName" title="A Page with Widget" transition="">
  <widget>
    <segment name="Tab One"><![CDATA[Tab one text here...]]></segment>
    <segment name="Tab Two"><![CDATA[Tab two text here...]]></segment>
  </widget>
  <note />
</page>
```