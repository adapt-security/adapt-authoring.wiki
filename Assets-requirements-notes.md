### Aim 
To create a list of requirements to cover all necessary requirements for the asset management feature.

## User stories
The following user stories should capture all _typical_ usage scenarios for the feature.

### Users
| Name | Description |
| :--- | :---------- |
| Jo | Jo is an author. |
| Anne | Anne is an author with asset read only permissions. |
| Bob | Bob is a user with edit permissions. |
| Carol | Carol is an admin with access to all areas of the application. |
| Sally | Sally is a developer using the API for her own applications. |

### Stories
| User | Story | Priority |
| :--- | :---- | :------- |
| Anne | Anne would like to be able to search, filter and select assets for content authoring | Won't |
| Jo | Jo would like to upload an asset | Must |
| Jo | Jo would like to upload a zip containing many different assets | Should |
| Jo | Jo would like to be able to search for specific assets. | Must |
| Jo | Jo would like to be able to update the attributes for an asset. | Must |
| Jo | Jo would like to be able to replace an existing asset file. | Should |
| Jo | Jo would like to be able to permanently delete an asset. | Must |
| Jo | Jo would like to be able to catalogue assets by assigning them to folders/collections. | Could |
| Jo | When editing courses, Jo can filter the asset library using search and tags. | Must |
| Jo | When editing courses, Jo can select individual assets from the asset library using folders/collections. | Could |
| Jo | When editing courses, Jo can upload new assets. When uploading Jo is able to select which folder/collection the assets should belong to. | Could |
| Bob | A user should be able to see which courses an asset is used in. | Should |
| Bob | A user can lock an asset to only be used with that course. | Won't |
| Carol | View all assets which aren't used anywhere | Should |
| Anne | Organise assets by size (sort) | Should |
| Anne | Search by file extension | Should |
| Jo | Upload composite asset | Should |

## Requirements
| ID | Description | MVP? |
| :-: | :--------- | ---- |
| AMXX | Able to upload a single asset file | Y |
| AMXX | Able to tag and asset and add a title and description when uploading and asset file | Y |
| AMXX | Able to tag and asset and add a title and description when uploading and asset file or multiple files in a zip | Y |
| AMXX | Able to query assets by title, description, file type and tag | Y |
| AMXX | Able to update the title, description and tags for an asset | Y |
| AMXX | Able to replace an asset file | Y |
| AMXX | Able to permanently delete an asset | Y |
| AMXX | Able to query which courses an asset is used in | Y |
| AMXX | Able to sort queried assets by size | Y |
| AMXX | Able to upload composite assets as a zip file that is uncompressed on build | Y |
| AMXX | Able to query assets by folder/collection | N |
| AMXX | Able to select folder/catalogue when uploading asset/s | N |
| AMXX | Able to query and view all assets that are not used by any content | N |
| AMXX | Able to catalogue assets using folders/collections (could, needs further defining and breaking down) | N |
| AMXX | Able to upload a zip file containing multiple assets | N |

### Missing requirements
_The following should be covered in the above requirements list (some of the below may need to be split into multiple requirements)._
- Able to generate a small thumbnail image for a single asset (include videos?)
- Able to retrieve a single asset file
- Able to retrieve a single asset thumbnail
- Able to view assets stored in multiple locations (e.g. Google Drive, Dropbox, SVN)
- Able to modify assets before they're stored
- Able to modify assets before they're retrieved 

## Implementation

### Legacy API

| Route | HTTP method | Description | Action |
| :---- | :---------: | :---------- | :----- |
| /api/asset | POST | Upload new asset | Replicate |
| /api/asset/:id | PUT | Update asset  | Replicate. The functionality for this is not fully developed. Only asset title, description and tags can be changed. |
| /api/asset/:id | GET | Returns a single asset record | Remove? not used by frontend. |
| /api/asset/:id | DELETE | Destroys a single asset | Remove? not used by frontend. |
| /api/shared/asset/:id | GET | Serves a single shared asset file | Remove, not used by frontend. |
| /api/asset/thumb/:id | GET | Serves a single asset thumbnail file | Rename to make consistent |
| /api/asset/serve/:id | GET | Serves a single asset file | Replicate |
| /api/asset/query | GET | Returns an array of asset records | Replicate |
| /api/asset/trash/:id | PUT | Soft deletes an asset | Rename and consolidate with restore into single route? |
| /api/asset/restore/:id | PUT | Restores a ‘soft’ deleted asset | Rename and consolidate with trash into single route? |

### New API

| Route | HTTP method | Description | Notes |
| :---- | :---------: | :---------- | :---- |
| /api/assets/??? | ??? | ??? | ??? |