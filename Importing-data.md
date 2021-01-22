Currently it is not possible to upload data through the webpage. The data must be located on the machine you are running annotation web on.

To import data, you must first create a dataset. This can be done from the dataset tab.

There are two ways to import data:
1. By manually adding subjects from the dataset page, and then importing an image sequence, one at the time.
2. By creating a folder structure representing subjects and recordings, and then importing all of these subjects in one go. This is great if you have a lot of data.
The folder structure required is: 
<Subject 1 ID>/
    <Recording 1 ID>/
        frame_0.mhd
        frame_1.mhd
        ....
