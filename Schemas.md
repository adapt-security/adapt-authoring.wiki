`GET`
- Single object?

## API changes
### Legacy approach
1. On opening the app, the client requests a package of all schemas from the server
1. User navigates to editor page, client decides which schema is needed + modifies according to enabled plugins

#### Pro/con
- Load everything *once* up-front
- Large initial load
- User may never view an editor page but will still load/cache all schemas
- Not all schemas necessarily used (actually very unlikely)
- Schemas could become outdated (unlikely)
- Scaffold needed to decide which schema is needed + make modifications according to applied plugins
- Broken schema === broken page

### Refactor approach
1. User navigates to editor page, client requests schema for current content
1. Server returns modified schema according to the content

#### Pro/con
- No up-front load
- Schema loaded on-the-fly as they're needed
- Get latest schema each time
- Small amount of data sent each request
- Adds number of requests needed
- Less work needed by scaffold, as API deals with building schema structure
- More secure, as user isn't sent every schema in the system, only those they have access to (and on an ad-hoc basis)