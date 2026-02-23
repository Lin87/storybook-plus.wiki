Storybook+ requests a **centralized** author biography JSON by default. The file name of this JSON file should be all lowercase without spaces and special characters. For example, the author name is "Ethan Lin", and the JSON file should be named as `ethanlin.json`.

Exception:
- If the `<author>` tag in `sbplus.xml` **contains text**, that inline content overrides the centralized biography.

Example (partial):

```json
{
  "name": "Joe Doe",
  "profile": "Joe Doe's info"
}
```

## Key fields

* `name` – author display name
* `profile` – author info; HTML tags are supported