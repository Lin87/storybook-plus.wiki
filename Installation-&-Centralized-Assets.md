This guide explains how to centralize Storybook+ assets — including the **SBPLUS APP** folder — so multiple presentations can share a single core installation.

Centralizing assets improves maintainability, reduces duplication, and ensures consistent global configuration across presentations.

## Overview

A centralized setup typically includes:

- A single **SBPLUS APP** directory (core scripts)
- A shared **manifest.json**
- Optional centralized:
  - Splash images
  - Author images
  - Author biography JSON files

Individual presentations then reference this centralized installation.

## Recommended Server Structure

Example centralized structure:

```
/storybook/ (root)
│
├── sbplus-app/
| ├── sources/
│ | | ├── css/
│ | | ├── images/
│ | | ├── scripts/
│ | | └── manifest.json
│ └── index.html
├── shared-assets/
│ ├── splash/
│ └── authors/
```

You may name these folders differently — just ensure paths match your configuration.

### Step 1: Centralize the SBPLUS APP Folder

Move the entire **SBPLUS APP** folder to a central location on your server.

Example: `https://yourdomain.edu/storybook/sbplus-app/`

This folder must include:

- All Storybook+ JavaScript files
- CSS
- Required runtime assets
- `manifest.json`
- `index.html`

This folder becomes the shared runtime for all presentations.

### Step 2: Configure the Centralized `manifest.json`

Inside the centralized `sbplus-app` directory, configure the manifest as followed:

```json
{
  "sbplus_root_directory": "https://yourdomain.edu/storybook/sbplus-app/sources/",
  "sbplus_splash_directory": "https://yourdomain.edu/storybook/sbplus-app/shared-assets/splash/",
  "sbplus_author_directory": "https://yourdomain.edu/storybook/sbplus-app/shared-assets/authors/",
}
```

- `sbplus_root_directory` - Path/URL to the `sbplus-app/sources` folder
- `sbplus_splash_directory` - Path/URL to the folder where splash images are stored
- `sbplus_author_directory` - Path/URL to the folder where author assets (images and JSON files) are stored.

## Viewing Presentation with Centralized Setup

With a centralized installation, you do **not** need to copy an `index.html` file into every Storybook+ presentation folder.

Instead:

- The **SBPLUS APP** runs from one central location.
- Presentations can live anywhere (same server, different directory, or even another domain).
- You load presentations dynamically using a URL query parameter.

This makes deployments cleaner and much more flexible.

### Using the `p` Query Parameter

Storybook+ supports a URL query parameter called: **`p`**.

The `p` parameter tells Storybook+ **where to find the presentation's `sbplus.xml` file**.

In other words:

> The centralized SBPLUS APP loads, then reads the `p` value to determine which presentation to display.

### Basic Example (Absolute Path)

If your centralized runtime is located at:

`https://yourdomain.edu/storybook/sbplus-app/`

and your presentation lives at:

`https://yourdomain.edu/course123/presentation-01/assets/sbplus.xml`

You can launch it like this:

`https://yourdomain.edu/storybook/sbplus-app/?p=https://yourdomain.edu/course123/presentation-01/assets/sbplus.xml`.

When the page loads:

1. The centralized SBPLUS APP initializes.
2. It reads the `p` parameter.
3. It loads the specified `sbplus.xml`.
4. The presentation renders.

### Using `sbplus_default_content_directory` (Recommended)

To avoid long absolute URLs, you can configure a base path in your centralized `manifest.json`:

```json
{
  "sbplus_default_content_directory": "https://yourdomain.edu/"
}
```

With this configuration, you only need to pass the relative path to the presentation.

Example:

`https://yourdomain.edu/storybook/sbplus-app/?p=course123/presentation-01/assets/sbplus.xml`

This approach:

- Keeps URLs shorter
- Reduces duplication
- Makes migrations easier
- Allows you to move all presentations by updating a single manifest value

### URL Encoding (Important)

The value passed to the `p` parameter must be URL encoded. URL encoding converts special characters into a format that can safely be transmitted in a URL. Browsers interpret certain characters (like `?` and `&`) as control symbols in URLs. If they appear inside your path without encoding, they can break the query string.

To encode the `p` value, you can use any online URL encoder tool. Google search for "URL encoder."

**Example of Encoded URL**

Unencoded:

`?p=https://yourdomain.edu/course123/presentation 01/assets/sbplus.xml`

Correctly encoded:

`?p=https%3A%2F%2Fyourdomain.edu%2Fcourse123%2Fpresentation%2001%2Fassets%2Fsbplus.xml`