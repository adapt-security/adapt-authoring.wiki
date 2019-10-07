## Modules
- Content **_abstract_**
  - Contentobject
  - Page
  - Article
  - Block
  - Component
- Contentplugin **_abstract_**
  - Component
  - Extension
  - Menu
  - Theme
- Schema
- **Clipboard** (outside of scope?)
- **Tags** (outside of scope?)

## Additional behaviour
- Content permissions: should just check for permissions on course?
- Enable plugin(s) for a single course
- Disable plugin(s) for a single course
- Set visibility of a course (sharing)
- Clean up content children on delete
- Add children on create(?)
- Install new content plugins
- Uninstall new content plugins
- Check for updates to existing content plugins
- Update existing content plugins
- Expose framework schemas to front-end
  - Switch to `.js` format
- Store `createdAt`, `updatedAt`/`updatedBy` on content items on `POST`/`PUT`
- Blacklist schema attributes
- Enable extensions by default on course create
- List courses using a content plugin
- Course creation adds full write permissions to course(?)

## For discussion
- Mapping `.js` server schemas to Backbone Forms
- How to handle rebuilds (currently 'rebuild' file written at specific points) - can this be defined in the schemas?
- Need to handle _sortOrder in the case that the position's changed/item removed (note: should specify _sortOrder from UI-side query) -- should this be sent from the UI-side?
- Need to look at how DB data is populated (particularly defaults):
  - Globals
  - Extension data (both on and off)
  - Merge all Bower plugin collections
  - ... anything else?
- Theme presets?