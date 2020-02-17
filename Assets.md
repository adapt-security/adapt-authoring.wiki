## Goal
To provide a back-end API for managing assets in the system. This API should be able to perform simple CRUD operations as well as some other more specialised functions.

## Original 'concept & vision' definition:
Below is a snippet from the [Concept and Vision](https://github.com/adaptlearning/documentation/blob/master/02_authoring_tool/01_concept_and_vision/adapt_authoring_concept_and_vision.pdf) document which outlines the original intention of asset management at a very high level:

> A part of the system, which enables the management of media files, including in-particular imagery. The purpose behind this is to enable the management of reusable resources and be able to report on their usage. For example:
>  - Reporting on the number of times a licensed image have been used
>  - Ability to change an asset centrally and get an overview of which courses use it and would need to be re-published for the change to take effect.

## Legacy features
- Asset upload
  * Metadata saved in DB
  * File stored in local file system
  * Thumbnail generated for file
- Update of asset metadata (e.g. title, description)
- Serving of file/thumbnail via API
- Tracking of asset usage throughout courses (temperamental)
- 'Soft' delete of assets (i.e. restriction from use in course, but not removed from system)

## Points for discussion
- What is an 'asset' (i.e. what kind of media should we support)
- Should use `AbstractApiModule`, which will cover the basic API set-up
- API endpoints:
  * `POST /`
  * `GET /`
  * `PUT /`
  * `DELETE /`?
  * `POST /query`
- Asset storage
  * Should be able to support multiple asset 'repositories' (e.g. local, SVN, One Drive)
    - Requirements?
    - Thumbnails
      * Video thumb (on rollover)
- How do we track usage/instances of assets in courses
- Is there a need for an optimisation pipeline? (could just need a hook for third-party code to use)
  - Image upload
  - Image download (i.e. add to course)
- Generic/reusable file upload API (to be used by other modules such as plugin manager)

## Requirements
- ???

## Resources
- [AbstractModule](https://github.com/adapt-security/adapt-authoring-core/blob/master/lib/abstractmodule.js)
- [adapt-authoring-api](https://github.com/adapt-security/adapt-authoring-api/)
- [adapt-authoring-content](https://github.com/adapt-security/adapt-authoring-content)
- [tagsModule](https://github.com/adapt-security/adapt-authoring-tags/blob/master/lib/tagsModule.js)

## Notes
- Asset module
- File storage module
- No permissions needed (...yet)
- Allow asset 'bundles' (e.g. animations)
- Allow .zip assets
- Update of asset files
- Delete of assets (+ files)
- 'Recycle bin' to allow undo of deleted assets
- Local file storage
- Should be able to support multiple asset 'repositories'
- Thumbnails (images & videos)
- Need to track where assets are used in courses (needs fleshing out)
- Research uses for an optimisation pipeline for images/video
- Generic/reusable file upload API (currently needed for assets, course import, plugin upload). Express middleware?
  * Investigate security restrictions for incoming files
  * File size limit

