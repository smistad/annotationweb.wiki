Annotation web is built using a web-based python framework called Django. To learn Django we highly recommend the [official tutorial](https://docs.djangoproject.com/en/2.2/intro/tutorial01/), however make sure you use the tutorial for the correct version of Django. Annotation web currently use Django version 2.2.

By default annotation web uses a sqlite3 database for storing all annotations and users. The images themselves are not stored in the database, but stored on disk with the path to the images stored in the database. Sqlite3 is a single file-based database, so the database is stored entirely in a single file called db.sqlite3 located in the root folder of annotation web. To backup your database simply copy the db.sqlite3 file.

**Wiki contents**
* [System overview](https://github.com/smistad/annotationweb/wiki/System-overview) - Overview of the system design, goal, code structure, etc.
* [Development setup](https://github.com/smistad/annotationweb/wiki/Development-setup) - Running annotation web locally on your machine
* [Server setup](https://github.com/smistad/annotationweb/wiki/Server-setup) - Running annotation web on a server
* [Importing data](https://github.com/smistad/annotationweb/wiki/Importing-data)
* [User management](https://github.com/smistad/annotationweb/wiki/User-management) - Create users, admins, change password, add 2FA for users ++
* [Setting up an annotation task](https://github.com/smistad/annotationweb/wiki/Setup-annotation-task)
* [Exporting annotated data](https://github.com/smistad/annotationweb/wiki/Export-annotations)