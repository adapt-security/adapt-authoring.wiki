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

### Config 

### Contentobject

### Page

### Article

### Block

### Component

## Contentplugin
- `/contentplugin/?:id` `GET`: 
  - Filter results
  - Sort results
- `/contentplugin/?:id` `POST`
- `/contentplugin/?:id` `PUT`/`PATCH`
- `/contentplugin/?:id` `DELETE`
- `/contentplugin/:id/install` `POST`
  - CLI?
- `/contentplugin/:id/uninstall` `POST`
  - CLI?
- `/contentplugin/:id/update` `POST`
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