# User-stories

### User types
- **Course admin**: manages courses, but doesn't necessarily add/edit content
- **Course creator**: creates and edits content
- **Course viewer**: 

### Stories
-


# Requirements

# API

## Reduce content/contentplugin APIs into a single consistent style
## Content
_(affects: course, config, contentobject, article, block, component)_
- `/api/content/:type/?:id`
## Content plugins
_(affects: component, extension, menu, theme)_
- `/api/contentplugin/:type/?:id`
- `/api/contentplugin/:type/:id/enable`
- `/api/contentplugin/:type/:id/disable`
- `/api/contentplugin/:type/:id/update`

## Make output API consistent
- `/api/adapt/import`
- `/api/adapt/download/:id`
- `/api/adapt/export/:id`
- `/api/adapt/publish/:id`
- `/api/adapt/preview/:id`

## Replace non-standard endpoints

- `/api/my/course` => `/api/content/course?createdBy=12345`
- `/api/shared/course` => `/api/content/course?shared=true`

## TODO
- Look into overhauling schemas API (only if necessary) `/api/schemas`
- `/api/theme/preview/:themename/:version` ??? => should assetmanager allow for this functionality?
- `/api/duplicatecourse/:id` => should be handled by clipboard