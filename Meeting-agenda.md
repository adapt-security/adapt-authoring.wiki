## Multitenancy
- Affected areas
  - Data (db)
  - Assets
  - Temp files (just course builds/exports?)
  - Plugins
- Requirements
  - Separation of the above areas
- Questions
  - Differentiator: user group? role?
  - Physical separation?
- Solutions
  - 1
    - **User groups/roles**: provide a way to categorise users and assign them different permissions
    - **Robust permissions**: should allow filtering of results on the back-end according to role/user group/sharing settings
    - **UI customisation according to permissions**: allow UI components to be rendered (or not) according to assigned permissions (shouldn't need to perform filtering of content according to permissions, as this will be handled by the back end)

## Workload
- Areas of responsibility + estimates (just a scale of 1-10 complexity atm...)
  - Assets 3
  - Auth/Roles/Users 5
  - Content 10
  - Install/upgrade 3
  - Mailer 1

## Approach
I anticipate we will split the team into working 'groups' (in all likelihood this will be one person). It is then that 'lead' dev's responsibility to do the following (with **1.** more of a collaborative step):

### 1. Sprint planning (work to go into each sprint)
  - GitHub issues
  - Requirements gathering
  - Problem solving
  - Any blockers/blocked areas
### 2. Sprints (1 or 2 weeks?)
  - Planning (only if anything extra is needed)
  - Daily stand-ups
  - Showcase
  - Retro
### 3. Post-sprints
  - Showcase
  - Code-reviews
  - Anything left outstanding/next steps

## AOB
- Problems left to solve
  - Auth
  - Content
  - Assets 
- Assign leads to areas of responsibility listed above
- What's needed? (bearing in mind we're trying to duplicate existing functionality)
  - Don't want to write specs
  - User stories?
  - Time estimation? (story points?)