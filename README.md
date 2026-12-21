# sdk-next
@staroverlay/sdk bridge SDK and @staroverlay/cli for building StarOverlay apps.

## Team files in app settings

Declare team files under `settings.properties` in your app manifest:

| Field | Schema example |
| --- | --- |
| Single file | `{ "type": "file", "accept": "image/*, .webm", "maxSize": 1048576 }` |
| Ordered files | `{ "type": "array", "items": { "type": "file" }, "minItems": 1, "maxItems": 4 }` |
| Files by key | `{ "type": "map", "values": { "type": "file" }, "maxEntries": 4, "keyPattern": "^[a-z]+$" }` |
| Custom field | `{ "type": "custom", "kind": "app.alert-media", "schema": { "type": "file" } }` |

`accept` is an optional comma-separated list of MIME types, MIME wildcards, or
filename extensions. `maxSize` is optional and measured in bytes. Maps can use
any field schema for their values. Use `object.properties` for fixed slots.
`custom.kind` is an app-defined editor/renderer hint; the nested `schema`
defines and validates the value without running app code.

Save ready asset IDs from the installing team's gallery, not URLs or metadata.
In a widget or applet, `window.StarOverlay.settings` contains a resolved object
at each file node:

```ts
{ id: string; url: string; mime: string; name: string | null; size: number }
```

Use `url` for media playback. If an asset was deleted, its runtime value is
`null` and its array position or map key is preserved. Legacy
`{ "type": "string", "format": "asset" }` fields still deliver strings.

## Demo preview mode

When a streamer edits an instance in the dashboard, the host loads your app in
an isolated preview iframe with `?preview=true` and sets `app.preview = true`
on the object returned by `window.StarOverlay.init()`.

```js
const app = await window.StarOverlay.init();
const isPreview = app.preview || new URLSearchParams(location.search).get("preview") === "true";

if (isPreview) {
  renderDemo(app.settings);
  app.onSettingsChange(renderDemo);
}
```

- `app.settings` starts with the instance's saved settings and updates live on
  every unsaved edit through `app.onSettingsChange(handler)`.
- Preview mode opens no live WebSocket connection and `app.channel.send()`
  returns `false`.
- Simulated preview events from the editor still reach `app.on(type, handler)`
  and `app.on("*", handler)` without affecting live sources.
- Avoid autoplaying audio on passive `onSettingsChange` updates; reserve sound
  playback for explicit event triggers.
