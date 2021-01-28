## Design goals

Annotation Web was created mainly to make it easy to annotate ultrasound videos. Annotaters are often clinicians who may not have high technical skills nor access to computers at the hospital where they can install software and store data. By making the system web-based, the users don't have to install anything, nor transfer any data. Everything is stored on the server and continously saving the annotations allows busy clinicians leave when they have to, and resume the annotation at a later time.

## Django

Annotation web is built using a web-based python framework called Django. To learn Django we highly recommend the [official tutorial](https://docs.djangoproject.com/en/2.2/intro/tutorial01/), however make sure you use the tutorial for the correct version of Django. Annotation web currently use Django version 2.2.

## Database

By default annotation web uses a sqlite3 database for storing all annotations and users. The images themselves are not stored in the database, but stored on disk with the path to the images stored in the database. Sqlite3 is a single file-based database, so the database is stored entirely in a single file called db.sqlite3 located in the root folder of annotation web. To backup your database simply copy the db.sqlite3 file.

## Code structure