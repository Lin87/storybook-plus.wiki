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

