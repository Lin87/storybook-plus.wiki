`sbplus.xml` is the XML file that contains or references presentation contents. It must be placed inside the **assets** folder.

It includes:

- Local configuration settings
- Presentation setup
- Sections and pages

## Local Configuration Settings

Immediately after the XML declaration, `<storybook>` is the outermost tag and defines settings as attributes.

```xml
<storybook accent="" pageImgFormat="jpg" splashImgFormat="jpg" mathjax="" downloadableFileName="">
  ...
</storybook>
```

Attributes:

- `accent`
  - Hex color for some UI elements to match theme/splash.
  - If empty, defaults to `sbplus_default_accent` in `manifest.json`.
- `pageImgFormat`
  - File format for page/slide images.
  - Defaults to `jpg` if empty.
- `splashImgFormat`
  - File format for the splash image.
  - Defaults to `jpg` if empty.
- `mathjax`
  - Enables math equation rendering.
  - Only value that turns it on is `on`. All other values treated as off.
- `downloadableFileName`
  - Holds the base filename for downloadable files.
  - If not specified, it defaults to the presentation title with spaces/special characters removed.

**Performance note:** Avoid enabling MathJax unless needed; it can significantly slow load time.

## Setup

The `<setup>` tag defines splash screen image, title, author, and other details. It may include an optional `splashImg` attribute for a centralized splash image path.

**Note:** If a splash image exists locally in `assets` with the same name as `splashImg` value (or default name `splash`), the local version overrides the centralized one.

```xml
<setup splashImg="">
  <title></title>
  <subtitle></subtitle>
  <length></length>
  <author name="Jon Doe"></author>
  <generalInfo>
    <![CDATA[<p>General information about the presentation goes here...</p>]]>
  </generalInfo>
</setup>
```

Nested tags:

- `<title>` – shown on splash screen and banner bar
- `<subtitle>` – optional; shown only on splash
- `<length>` – approximated duration; shown only on splash
- `<author name="...">...</author>`
  - `name` attribute stores author name used for file naming.
  - If the tag contains content, it overrides centralized biography JSON.
- `<generalInfo>` – optional; shown under "General Information" menu item
  - Use CDATA for HTML content.

## Sections

A section is used to group a collection of pages. The XML can contain multiple sections but must have at least one. Each section can include multiple pages.

```xml
<section title="">
    ...
</section>
```

If there is more than one section, the `title` attribute will default to "Section #", where # represents the section number. If there is only one section, the section header/title will not be displayed.

## Page Types

In Storybook+, pages are slides (the terms "page" and "slide" are interchangeable).

Supported page types:

- `image`
- `image-audio`
- `bundle`
- `kaltura`
- `brightcove`
- `youtube`
- `video` (local)
- `html`
- `quiz`

### Common structure (non-quiz)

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

### Page Type: `image`

Use when there is one image to display.

- Image file goes in **pages** folder.

Example:

```xml
<page type="image" src="fileName" title="An Image Page" transition="">
  <note />
</page>
```