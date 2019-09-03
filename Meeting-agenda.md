## Multitenancy
- Affected areas
  - Data (db)
  - Assets
  - Temp files (just course builds/exports?)
  - Plugins
- Requirements
  - Physical separation?
- Solutions
  - 1
    - **User groups/roles**: provide a way to categorise users and assign them different permissions
    - **Robust permissions**: should allow filtering of results on the back-end according to role/user group/sharing settings
    - **UI customisation according to permissions**: allow UI components to be rendered (or not) according to assigned permissions (shouldn't need to perform filtering of content according to permissions, as this will be handled by the back end)

## Workload
- What needs to be done + estimates
- Sprint planning (what goes into which sprint)
  - GitHub issues
  - Requirements gathering
  - Problem solving
  - Any blockers/blocked areas

## Approach
- Sprints (1 or 2 weeks?)
  - Planning (only if anything extra is needed)
  - Daily stand-ups
  - Showcase
  - Retro
- Post-sprints
  - Showcase
  - Code-reviews
  - TODOs

## AOB
- Problems left to solve
  - Auth
  - Content
  - Assets 
- Areas of responsibility:
  - Assets
  - Content
  - Auth/Users/Roles/User groups
- What's needed? (bearing in mind we're trying to duplicate existing functionality)
  - Don't want to write specs
  - User stories?
  - Time estimation? (story points?)