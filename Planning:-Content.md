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
| View which courses are in the system | `A`,`C`,`V` |
| Add new courses | `A`,`C`,`V` |
| Import courses from existing authoring tool instances | `A`,`C`,`V` |
| Remove courses | `A`,`C`,`V` |
| Add content to a course I have access to | `A`,`C`,`V` |
| Edit content to a course I have access to | `A`,`C`,`V` |
| Remove content from a course I have access to | `A`,`C`,`V` |
| Change the theme of a course I have access to | `A`,`C`,`V` |
| Change the menu of a course I have access to | `A`,`C`,`V` |
| Use an extension in a course I have access to | `A`,`C`,`V` |
| Remove an extension from a course I have access to | `A`,`C`,`V` |
| Configure who has access to a course I have created/own | `A`,`C`,`V` |
| Preview a course | `A`,`C`,`V` |
| Download a course | `A`,`C`,`V` |
| Export a course | `A`,`C`,`V` |

## API

### Reduce content/contentplugin APIs into a single consistent style
#### Content
_(affects: course, config, contentobject, article, block, component)_
- `/api/content/:type/:id?` `POST,GET,PUT,DELETE`
#### Content plugins
_(affects: component, extension, menu, theme)_
- `/api/contentplugin/:type/:id?` `POST,GET,PUT,DELETE`
- `/api/contentplugin/:type/:id/enable` `POST`
- `/api/contentplugin/:type/:id/disable` `POST`
- `/api/contentplugin/:type/:id/update` `POST`

### Make output API consistent
- `/api/adapt/import` `POST`
- `/api/adapt/download/:id` `POST`
- `/api/adapt/export/:id` `POST`
- `/api/adapt/publish/:id` `POST`
- `/api/adapt/preview/:id` `POST`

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