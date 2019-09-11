# API
## Content 
_(affects: course, config, contentobject, article, block, component)_

`/api/:type/?:id` **OR** `/api/content/:type/?:id`

Second option would eliminate any clashes with other APIs (e.g. /api/config for server config), and makes the endpoint a bit more self-explanatory

- `/api/my/course` => `/api/content/course?createdBy=12345`
- `/api/shared/course` => `/api/content/course?shared=true`

## Content plugins
- `/api/contentplugin/:type/?:id`
- `/api/contentplugin/:type/:id/enable`
- `/api/contentplugin/:type/:id/disable`
- `/api/contentplugin/:type/:id/update`

## Adapt framework output
- `/api/adapt/import`
- `/api/adapt/download/:id`
- `/api/adapt/export/:id`
- `/api/adapt/publish/:id`
- `/api/adapt/preview/:id`

## TODO
- SCHEMAS
- `/api/theme/preview/:themename/:version` ???
- `/api/duplicatecourse/:id`