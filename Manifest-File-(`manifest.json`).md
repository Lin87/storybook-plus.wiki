The manifest is a JSON file storing **global settings and configurations** for Storybook+ presentations that reference it.

Example (partial):

```json
{
  "sbplus_hotjar_site_id": "",
  "sbplus_ga_tracking": {
    "measurement_id": "",
    "gTag_id": ""
  },
  "sbplus_root_directory": "sources/",
  "sbplus_default_content_directory": "",
  "sbplus_splash_directory": "",
  "sbplus_author_directory": "",
  "sbplus_default_accent": "#642667",
  "sbplus_copyright_notice": "",
  "sbplus_kaltura_id": 0123456,
  "sbplus_brightcove_id": 0123456,
  "sbplus_download_files": [
    { "label": "Transcript", "format": "pdf" }
  ],
  "sbplus_custom_menu_items": [
    { "name": "Help", "icon": "help", "content": "information on how to get help" }
  ]
}
```

## Key fields

* `sbplus_hotjar_site_id` – HotJar site ID.
* `sbplus_ga_tracking` – Google Analytics measurement ID and optional GTM ID.
* `sbplus_root_directory` – path to the sources directory.
* `sbplus_splash_directory` – path to directory holding splash image(s).
* `sbplus_author_directory` – path to directory holding author image and biography files.
* `sbplus_default_accent` – default accent hex color for buttons and hover/active UI states.
* `sbplus_copyright_notice` – copyright text to display.
* `sbplus_kaltura_id` – Kaltura organization ID (if used).
* `sbplus_brightcove_id` – Brightcove account ID (if used).
* `sbplus_download_files` – array of supported download formats:
  - `label` – UI label text
  - `format` – file extension/format (e.g., pdf, mp4, mp3, zip)
* `sbplus_custom_menu_items` – array of objects that become menu items under the menu:
  - `name` – menu item name
  - `icon` – icon name (if applicable)
  - `content` – content shown in the menu item