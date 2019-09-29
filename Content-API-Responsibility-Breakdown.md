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
- Ability to retrieve items
  - Ability to filter results on API-side
  - Ability to sort results on API-side
- Ability to create new items
- Ability to edit existing items
- Ability to remove existing items
- Can we add functionality to existing handlers? (e.g. AM store asset file)

## Content
- How to handle hierarchical content creation/deletion (hooks/events?)

### Course
- Ability to set the theme for an existing course
- Ability to set the menu for an existing course
- Ability to add an extension to an existing course
- Ability to remove an extension from an existing course
- Ability to make the course accessible to other users

### Config 
### Contentobject
### Page
### Article
### Block
### Component
## Contentplugin
- Ability to view plugins in the application
- Ability to install plugins to the application (cli?)
- Ability to remove plugins from the application (cli?)
- Ability to update plugins in the application (cli?)
- Ability to disable plugins in the application
- Ability to add a plugin to every new course

### Component
### Extension
### Menu
### Theme