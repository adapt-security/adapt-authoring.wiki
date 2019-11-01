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
}</code></pre></td></table>

## Changes

* Move `legend` to `title`
* Move `help` to `description`
* Move required status to parent object
* Use `enum` field for Select options and set `_backboneForms": "Select"`
* Derive Backbone Forms type (currently `inputType`) from `type` where possible, unless overriden:
  * `"type": "string"` → `Text`
  * `"type": "boolean"` → `Checkbox`
  * `"type": "number"` → `Number`
```