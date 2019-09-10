# API
/api/content/:type/?:id	[POST,GET,PUT,PATCH,DELETE]

Schema

/api/extension/disable/:courseid	POST		:ballot_box_with_check:
/api/extension/enable/:courseid	POST		:ballot_box_with_check:
/api/menu/:menuid/makeitso/:courseid	POST		:ballot_box_with_check:
/api/theme/:themeid/makeitso/:courseid	POST		:ballot_box_with_check:
/api/theme/preview/:themename/:version

/api/duplicatecourse/:id	GET		:ballot_box_with_check:
/api/my/course	GET		:ballot_box_with_check:
/api/shared/course

/api/upload/contentplugin

Componenttype
Route	Method	Description	Used?
/api/componenttype/:id	GET		
/api/componenttype/:id	PATCH		
/api/componenttype/:id	PUT		
/api/componenttype/checkversion/:id	GET		:ballot_box_with_check:
/api/componenttype/update	POST		
/api/componenttype	GET		:ballot_box_with_check:
Extensiontype
Route	Method	Description	Used?
/api/extensiontype/:id	GET		
/api/extensiontype/:id	PATCH		
/api/extensiontype/:id	PUT		
/api/extensiontype/checkversion/:id	GET		:ballot_box_with_check:
/api/extensiontype/update	POST		
/api/extensiontype	GET		:ballot_box_with_check:
Menutype
Route	Method	Description	Used?
/api/menutype/:id	GET		
/api/menutype/:id	PATCH		
/api/menutype/:id	PUT		
/api/menutype/checkversion/:id	GET		
/api/menutype/update	POST		
/api/menutype	GET		:ballot_box_with_check:
Themetype
Route	Method	Description	Used?
/api/themetype/:id	GET		
/api/themetype/:id	PATCH		
/api/themetype/:id	PUT		
/api/themetype/checkversion/:id	GET		:ballot_box_with_check:
/api/themetype/update	POST		
/api/themetype

Output
Route	Method	Description	Used?
/api/output/:type/preview/:courseid	GET		:ballot_box_with_check:
/api/output/:type/publish/:courseid	GET		:ballot_box_with_check:
Non-API
The below routes are not passed through the API router, but should be.

/download/:tenant/:course/:title/download.zip GET
/download/:tenant/:course GET
/export/:tenant/:course/download.zip GET
/export/:tenant/:course	GET
/import	POST
/importsource POST

/preview/:tenant/:course/* GET

# Code listing

# AOB
- Interchangeable schemas
