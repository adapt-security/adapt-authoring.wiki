Welcome to the adapt-authoring wiki!

- [User stories spreadsheet](https://docs.google.com/spreadsheets/d/1NWwvlx9joJ79aEBChFLZLNf7QCmMjqWzWRX334E87Fk)

## Useful docs

* [Original server restructure docs](https://github.com/adaptlearning/documentation/tree/master/02_authoring_tool/04_feature_development/server_restructure)
* [Module boot worked example](https://github.com/adaptlearning/documentation/blob/master/02_authoring_tool/04_feature_development/server_restructure/AAT-module-boot.pdf)
* [Authoring tool boot illustration](https://github.com/adaptlearning/documentation/blob/master/02_authoring_tool/04_feature_development/server_restructure/AAT-boot.pdf)
* [Original Auth API and use case doc](https://docs.google.com/document/d/1lIIGuY5EAmLq7Xhrk9ybjCM690C4bbGm0y0rkynE5KY/edit#heading=h.3kflusqe4fbn)
* [Original assets API and use case doc](https://docs.google.com/document/d/19veTYxGN96B30pt80gaPam25hxoRkseaxnBpo5sAYLk/edit#)
* [adapt-authoring ESDocs](http://code.tomtaylor.name/ls/esdoc/index.html)

Example package.json (for demonstration purposes):
```json
{
  "name": "adapt-authoring",
  "version": "0.11.0",
  "description": "A server-based user interface for authoring eLearning courses using the Adapt Framework.",
  "homepage": "https://github.com/adapt-security/adapt-authoring",
  "license": "GPL-3.0",
  "repository": "github:adapt-security/adapt-authoring",
  "scripts": {
    "debug": "node --inspect-brk bin/cli debug",
    "docs": "node bin/cli docs",
    "generate-config": "node bin/cli generate-config",
    "lint": "node bin/cli lint",
    "start": "node bin/cli start",
    "test": "node bin/cli test"
  },
  "dependencies": {
    "adapt-authoring-adaptFramework": "github:adapt-security/adapt-authoring-adaptFramework#content",
    "adapt-authoring-api": "github:adapt-security/adapt-authoring-api#content",
    "adapt-authoring-auth": "github:adapt-security/adapt-authoring-auth",
    "adapt-authoring-authored": "github:adapt-security/adapt-authoring-authored",
    "adapt-authoring-config": "github:adapt-security/adapt-authoring-config",
    "adapt-authoring-core": "github:adapt-security/adapt-authoring-core",
    "adapt-authoring-jsonschema": "github:adapt-security/adapt-authoring-jsonschema",
    "adapt-authoring-lang": "github:adapt-security/adapt-authoring-lang",
    "adapt-authoring-logger": "github:adapt-security/adapt-authoring-logger",
    "adapt-authoring-middleware": "github:adapt-security/adapt-authoring-middleware",
    "adapt-authoring-mongodb": "github:adapt-security/adapt-authoring-mongodb",
    "adapt-authoring-server": "github:adapt-security/adapt-authoring-server",
    "adapt-authoring-tags": "github:adapt-security/adapt-authoring-tags"
  },
  "devDependencies": {
    "adapt-authoring-docs": "github:adapt-security/adapt-authoring-docs",
    "adapt-authoring-lint": "github:adapt-security/adapt-authoring-lint",
    "adapt-authoring-testing": "github:adapt-security/adapt-authoring-testing"
  },
  "engines": {
    "node": "12.x"
  }
}
```


```
module.exports = {
  "adapt-authoring-roles": {
    "roleDefinitions": [
      {
        "shortName": "superuser",
        "displayName": "Super user",
        "scopes": ["*:*"]
      }
    ],
    "defaultRoles": ["superuser"]
  }
  "adapt-authoring-sessions": {
    "secret": "thisismyauthtokensecret",
    "sameSite": 'strict'
  }
};
```
```
module.exports = {
  "roleDefinitions": [
      {
        "shortName": "authduser",
        "displayName": "Authenticated User",
        "scopes": [
          "clear:session",
          "read:config",
          "read:lang",
          "write:me",
          "disavow:auth",
        ]
      },
      {
        "shortName": "contentcreator",
        "displayName": "Content creator",
        "extends": 'authduser',
        "scopes": [
          "read:schema",
          "read:content",
          "read:contentplugin",
          "write:content",
          "preview:adapt",
          "publish:adapt",
          "import:adapt",
          "export:adapt",
          "read:tags",
          "write:tags",
          "read:revisions"
        ],
      },
      {
        "shortName": "superuser",
        "displayName": "Super user",
        "scopes": ["*:*"]
      },
      {
        "shortName": "useradmin",
        "displayName": "User admin",
        "scopes": [
          "read:users",
          "register:users",
          "write:users"
        ]
      }
    ],
    "defaultRoles": ["authduser"]
}
```