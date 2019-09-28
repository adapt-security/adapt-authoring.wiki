**Content**: content object, article, block, component<br>
**Content plugins**: components, extensions, menus, themes

## Generic content
- How to handle hierarchical content creation/deletion (hooks/events?)

## Course
- Ability to set the theme for an existing course
- Ability to set the menu for an existing course
- Ability to add an extension to an existing course
- Ability to remove an extension from an existing course
- Ability to make the course accessible to other users

## Content plugins - how do we do the below with adapt-cli?
- Ability to view plugins in the application
- Ability to install plugins to the application (cli?)
- Ability to remove plugins from the application (cli?)
- Ability to update plugins in the application (cli?)
- Ability to disable plugins in the application
- Ability to add a plugin to every new course

## Adapt/output
- Ability to generate a preview of a course
- Ability to create a 'runnable' course package
- Ability to download a 'runnable' course package
- Ability to export the source code for a course in a format recognised by the framework tools
- Ability to download a course export
- Build process:
  1. Generate JSON files from DB data
  1. Generate source code for course
  1. Pre-build customisations
    - Ability to modify course data prior to course build
    - Ability to modify course files prior to course build
  1. Run framework build
  1. Post-build customisations
    - Ability to modify course data post build ???
    - Ability to modify course files post build ???

## Clipboard
- Ability to duplicate existing content items

## Tags
- CRUD
- Plugin to add tags to any DB item

## AbstractAPIModule
- Ability to retrieve items
  - Ability to filter results on API-side
  - Ability to sort results on API-side
- Ability to create new items
- Ability to edit existing items
- Ability to remove existing items
- Can we add functionality to existing handlers? (e.g. AM store asset file)

## Misc
- file upload
- Outline each levels responsibility:
  - AbstractAPIModule:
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