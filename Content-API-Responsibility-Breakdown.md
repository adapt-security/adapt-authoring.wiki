## Inheritance hierarchy
  - AbstractAPIModule
    - Content
      - Contentobject
      - Page
      - Article
      - Block
      - Component
    - Contentplugin
      - Component
      - Extension
      - Menu
      - Theme

## AbstractAPIModule
- `GET`: 
  - Filter results
  - Sort results
- `POST`
- `PUT`/`PATCH`
- `DELETE`
- Allow extending of base handler functionality

## Content

### Course
- Route: `/api/content/course`
- Enabled methods: `GET`, `POST`, `PUT`/`PATCH`, `DELETE`

### Config 
- Route: `/api/content/config`
- Enabled methods: `GET`, `POST`, `PUT`/`PATCH`, `DELETE`

### Content object
- Route: `/api/content/contentobject`
- Enabled methods: `GET`, `POST`, `PUT`/`PATCH`, `DELETE`

### Page
- Route: `/api/content/page`
- Enabled methods: `GET`, `POST`, `PUT`/`PATCH`, `DELETE`

### Article
- Route: `/api/content/article`
- Enabled methods: `GET`, `POST`, `PUT`/`PATCH`, `DELETE`

### Block
- Route: `/api/content/block`
- Enabled methods: `GET`, `POST`, `PUT`/`PATCH`, `DELETE`

### Component
- Route: `/api/content/component`
- Enabled methods: `GET`, `POST`, `PUT`/`PATCH`, `DELETE`

## Contentplugin
- Route: `/api/contentplugin/:type`
- Enabled methods: `GET`, `POST`, `PUT`/`PATCH`, `DELETE`
- `/:id/install` `POST`
  - CLI?
- `/:id/uninstall` `POST`
  - CLI?
- `/:id/update` `POST`
  - CLI?
- Ability to disable plugins in the application
- Ability to add a plugin to every new course

### Component

### Extension
- Ability to add an extension to an existing course
- Ability to remove an extension from an existing course

### Menu
- Ability to set the menu for an existing course

### Theme
- Ability to set the theme for an existing course

## Other 
- Ability to make the course accessible to other users
- Calling APIs internally

## To-do list
- Abstract modules:
  - Content
  - Contentplugin
- Modules:
  - Contentobject
  - Page
  - Article
  - Block
  - Component
  - Component
  - Extension
  - Menu
  - Theme
  - **Clipboard**
  - **Tags**
- Additional behaviour:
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
  - ??? How to handle rebuilds (currently 'rebuild' file written at specific points) - can this be defined in the schemas?
  - ??? Need to handle _sortOrder in the case that the position's changed/item removed (note: should specify _sortOrder from UI-side query) -- should this be sent from the UI-side?
  - Course creation adds full write permissions to course(?)