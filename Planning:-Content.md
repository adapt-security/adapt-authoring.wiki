# API
## Content 
course, config, contentobject, article, block, component
- /api/:type/?:id

OR

- /api/content/:type/?:id
- /api/contentplugin/:type/?:id

This would eliminate any clashes with other APIs (e.g. /api/config for server config), and makes the endpoint a bit more self-explanatory
***
- /api/my/course => /api/content/course?createdBy=12345
- /api/shared/course => /api/content/course?shared=true
***
- /api/contentplugin/:type/:id/enable
- /api/contentplugin/:type/:id/disable
- /api/contentplugin/:type/:id/update

Schema

/api/theme/preview/:themename/:version ???

/api/duplicatecourse/:id GET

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