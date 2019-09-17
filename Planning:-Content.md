## Definitions 
See below for definitions for any terms which are used throughout this document.

### General terms
- **Content**: used to refer to course content, and covers: content objects (i.e. pages & menus), articles, blocks and components.

### User types
- **Admin**: manages courses, but doesn't necessarily add/edit content
- **Creator**: creates and edits content
- **Viewer**: has read-only access to courses

## General notes

Course permissions should be enhanced to allow the following on a per-user/user-group basis:
- Create
- Edit
- Delete (OK to be combined with edit?)
- Preview
- Publish
- Export

## Requirements
| Requirement | User(s) |
| ----------- | ------- |
| View which courses are in the system |  |
| Add new courses |  |
| Import courses from existing authoring tool instances |  |
| Remove courses |  |
| Add content to a course I have access to |  |
| Edit content to a course I have access to |  |
| Remove content from a course I have access to |  |
| Change the theme of a course I have access to |  |
| Change the menu of a course I have access to |  |
| Use an extension in a course I have access to |  |
| Remove an extension from a course I have access to |  |
| Configure who has access to a course I have created/own |  |
| Preview a course |  |
| Download a course |  |
| Export a course |  |

## API

### Reduce content/contentplugin APIs into a single consistent style
#### Content
_(affects: course, config, contentobject, article, block, component)_
- `/api/content/:type/?:id`
#### Content plugins
_(affects: component, extension, menu, theme)_
- `/api/contentplugin/:type/?:id`
- `/api/contentplugin/:type/:id/enable`
- `/api/contentplugin/:type/:id/disable`
- `/api/contentplugin/:type/:id/update`

### Make output API consistent
- `/api/adapt/import`
- `/api/adapt/download/:id`
- `/api/adapt/export/:id`
- `/api/adapt/publish/:id`
- `/api/adapt/preview/:id`

### Replace non-standard endpoints

- `/api/my/course` => `/api/content/course?createdBy=12345`
- `/api/shared/course` => `/api/content/course?shared=true`

### Handle complex course/content permissions in middleware

Any course-specific permissions should be added as express middleware to the `content`/`contentplugin` Routers. **Auth module should allow this**.

## TODO
- Look into overhauling schemas API (only if necessary) `/api/schemas`
- `/api/theme/preview/:themename/:version` ??? => should assetmanager allow for this functionality?
- `/api/duplicatecourse/:id` => should be handled by clipboard

## For discussion
- Should we use a prefix for content/plugins? (i.e. `api/content`, `api/contentplugin`)
- Should course content be restricted by user/user group/both