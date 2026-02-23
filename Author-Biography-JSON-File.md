Storybook+ requests a **centralized** author biography JSON by default.

Exception:
- If the `<author>` tag in `sbplus.xml` **contains text**, that inline content overrides the centralized biography.

Example:

```json
{
  "name": "Joe Doe",
  "profile": "Joe Doe's info"
}
```

## Key fields

* `name` – author display name
* `profile` – author info; HTML tags are supported

## Author naming convention

The `<author>` tag's `name` value is reformatted:

- lowercased
- spaces and special characters removed

Example:

- "Ethan Lin" → "ethanlin"

Storybook+ uses this formatted value as the file name when requesting centralized author photo and biography.