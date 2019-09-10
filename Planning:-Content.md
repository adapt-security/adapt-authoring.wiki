# API
/api/content/:type/?:id	[POST,GET,PUT,PATCH,DELETE]

Schema

/api/extension/disable/:courseid POST
/api/extension/enable/:courseid	POST
/api/menu/:menuid/makeitso/:courseid POST
/api/theme/:themeid/makeitso/:courseid POST
/api/theme/preview/:themename/:version

/api/duplicatecourse/:id GET
/api/my/course GET
/api/shared/course

/api/upload/contentplugin

/api/componenttype/:id	GET		
/api/componenttype/:id	PATCH		
/api/componenttype/:id	PUT		
/api/componenttype/checkversion/:id GET
/api/componenttype/update POST
/api/componenttype GET

/api/extensiontype/:id GET		
/api/extensiontype/:id PATCH		
/api/extensiontype/:id PUT		
/api/extensiontype/checkversion/:id GET
/api/extensiontype/update POST
/api/extensiontype GET

/api/menutype/:id GET		
/api/menutype/:id PATCH		
/api/menutype/:id PUT		
/api/menutype/checkversion/:id GET		
/api/menutype/update POST		
/api/menutype GET

/api/themetype/:id GET		
/api/themetype/:id PATCH		
/api/themetype/:id PUT
/api/themetype/checkversion/:id	GET
/api/themetype/update POST		
/api/themetype

/api/output/:type/preview/:courseid GET
/api/output/:type/publish/:courseid GET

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
- Unit tests
- Style guide