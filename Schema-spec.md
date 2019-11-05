## Examples

<table>
<tr><th>Current</th><th>Proposed</th></tr>
<tr><td><pre><code>"_direction": {
  "type": "string",
  "required": true,
  "default": "ltr",
  "title": "Text direction",
  "inputType": {
    "type": "Select",
    "options": [
      "ltr",
      "rtl"
    ]
  },
  "validators": [
    "required"
  ],
  "help": ""
}</code></pre></td>
<td><pre><code>"_direction": {
  "type": "string",
  "title": "Text direction",
  "default": "ltr",
  "enum": [
    "ltr",
    "rtl"
  ],
  "_backboneForms": "Select"
}</code></pre></td></tr>
<tr><td><pre><code>"_isEnabled": {
  "type": "boolean",
  "default": false,
  "title": "Is enabled",
  "inputType": "Checkbox",
  "validators": [],
  "help": "Controls whether the..."
}</code></pre></td>
<td><pre><code>"_isEnabled": {
  "type": "boolean",
  "title": "Is enabled",
  "description": "Controls whether the...",
  "default": false
}</code></pre></td></tr>
<tr><td><pre><code>"heroImage": {
  "type": "string",
  "title": "Preview image",
  "default": "",
  "inputType": "Asset:image",
  "validators": [],
  "editorOnly": true,
  "help": "The image that will be..."
}</code></pre></td>
<td><pre><code>"heroImage": {
  "type": "string",
  "title": "Preview image",
  "description": "The image that will be...",
  "default": "",
  "_adapt": {
    "editorOnly": true
  },
  "_backboneForms": {
    "type": "Asset",
    "media": "image"
  }
}</code></pre></td>
</tr></table>

## Changes

* Move `legend` to `title`
* Move `help` to `description`
* Move required status to parent object
* Use `enum` field for Select options and set `_backboneForms": "Select"`
* Derive Backbone Forms type (currently `inputType`) from `type` where possible, unless overriden:
  * `"type": "string"` → `Text`
  * `"type": "boolean"` → `Checkbox`
  * `"type": "number"` → `Number`
* Move `editorOnly` and `translatable` to `_adapt` object

## Fields

#### `$id`
`https://www.adaptlearning.org`
#### `$schema`
`http://json-schema.org/draft-07/schema#`
#### `type`
`string` / `number` / `object` / `array` / `boolean`
#### `title`
Form label
#### `description`
Form tooltip description (currently `help`)
#### `default`
Default value (if not a required field)
#### `required`
List any child fields in `properties` that are mandatory
#### `properties`
Child fields if `"type": "object"`
#### `items`
Child fields if `"type": "array"`
#### `_adapt`
Custom fields not part of Mongoose or Backbone Forms e.g. `editorOnly`, `translatable`
#### `_backboneForms`
Backbone Forms Editor string if not derivable from `type` e.g. `TextArea` for CKEditor. Can also be an object for additional fields e.g.
```json
{
  "type": "CodeEditor",
  "mode": "json"
}
```