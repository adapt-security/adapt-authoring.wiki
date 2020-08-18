### Install
```js
.install(plugin = "", cwd = process.cwd())
```
Parameter | Type | Default | Description
-- | -- | -- | --
plugin | String | `""` | Optional. Title of plugin e.g. `contrib-languagePicker` and optional version e.g. `@4.0.0`
cwd | String | `process.cwd()` | Optional. Root path of the framework installation
#### Returns
`Promise` resolving to the plugin(s) parsed bower JSON.

### Uninstall
```js
.uninstall(plugin, cwd = process.cwd())
```
Parameter | Type | Default | Description
-- | -- | -- | --
plugin | String | | Required. Title of plugin e.g. `contrib-spoor`
cwd | String | `process.cwd()` | Optional. Root path of the framework installation
#### Returns
`Promise`

### Update
```js
.update(plugin = "", cwd = process.cwd())
```
Parameter | Type | Default | Description
-- | -- | -- | --
plugin | String | `""` | Optional. Title of plugin e.g. `contrib-accordion` and optional version e.g. `@5.0.0`
cwd | String | `process.cwd()` | Optional. Root path of the framework installation
#### Returns
`Promise` resolving to the plugin's parsed bower JSON.

```js
.getUpdateInfo(plugin = "", cwd = process.cwd())
```
Parameter | Type | Default | Description
-- | -- | -- | --
plugin | String | `""` | Optional. Title of plugin e.g. `contrib-matching`
cwd | String | `process.cwd()` | Optional. Root path of the framework installation
#### Returns
`Promise` resolving to array/object with plugin update info e.g.
```json
[
  {
    "name": "adapt-contrib-accordion",
    "updatable": true,
    "installed": "4.0.0",
    "compatible": "5.0.0",
    "latest": "5.0.0"
  },
  {
    "name": "adapt-contrib-spoor",
    "updatable": false,
    "installed": "3.3.2",
    "compatible": "3.3.2",
    "latest": "3.3.2"
  }
]
```