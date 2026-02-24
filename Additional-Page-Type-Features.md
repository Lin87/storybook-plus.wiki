These features apply to all or specific page types.

## Prevent Autoplay

Audio and video page types can include a `preventAutoplay="true"` attribute to prevent audio/video autoplay even if globally enabled.

```xml
<page type="image-audio" src="fileName" title="An Image and Audio Page" transition="">
  <note />
</page>
```

## Copy to Clipboard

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

## Markers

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

## Description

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

## Widget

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