## Design goals

First of all, Annotation Web was created mainly to make it easy to annotate ultrasound videos.

### Web-based
Annotaters are often clinicians who may not have high technical skills nor access to computers at the hospital where they can install software and store data. By making the system web-based, the users don't have to install anything, nor transfer any data. Everything is stored on the server and continously saving the annotations allows busy clinicians leave when they have to, and resume the annotation at a later time. Since many researchers today are using Python, we choose to use the Python web framework Django. To learn Django we highly recommend the [official tutorial](https://docs.djangoproject.com/en/2.2/intro/tutorial01/), however make sure you use the tutorial for the correct version of Django. Annotation web currently use Django version 2.2.

### Fast interactive frontend
Ultrasound is essentially a temporal imaging modality, and it is essential for experts to see the ultrasound video playing, and being able to scroll back and forth, to know where the important structures/tissue types are in order to properly annotate the images. One option could be to use the <video> HTML element to have playback of the ultrasound video. However, this has several downsides: 1) visualizing annotations on top of the video would be difficult, 2) videos often compress the data, 3) there exist many video codecs and proper playback requires the user to have the codec installed, 4) ultrasound recordings are not always stored as videos, but instead a series of images. Thus, we instead decided to use [HTML canvas](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API) to draw the ultrasound images in the browser manually using javascript. This may sound complicated, but is actually very simple. With HTML canvas, we can draw aribtrary 2D geometry using javascript: bounding boxes, splines, lines, dots etc. on top of the ultrasound image. When a user starts to annotate an ultrasound sequence, the browser will load every image in the sequence using HTTP requests, and will store the ultrasound images in memory. Thus, when the ultrasound sequence is finally loaded, playback is very fast and smooth. However, if you have very long ultrasound sequences, memory usage and loading time can become an issue. The images are currently transferred using png and lossless compression.

### Modular structure

### Extendable


## Database

By default annotation web uses a sqlite3 database for storing all annotations and users. The images themselves are not stored in the database, but stored on disk with the path to the images stored in the database. Sqlite3 is a single file-based database, so the database is stored entirely in a single file called db.sqlite3 located in the root folder of annotation web. To backup your database simply copy the db.sqlite3 file.

## Code structure