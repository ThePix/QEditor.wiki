# Get QEditor

Firstly, you need QEditor. Click the "Code" button towards the top right of the [home page](https://github.com/ThePix/QEditor), and select "Download ZIP". The code will be downloaded as a ZIP file; you need to extract that into a convenient location.


# Install Python

Some systems (not Windows) have Python pre-installed. Open a command line, and type this to verify:

```
python --version
```

If you get an error, you need to install Python. If the version is 2. something, you need to install a more recent version. I have been using 3.11, and you may need a version around that.

You can download Python from here:

https://www.python.org/downloads/

Check it works (as above). If not, you may need to add Python to your path manually. On Windows, open File Manager and find the Python.exe file; it is probably here: ` C:\Users\[user]\AppData\Local\Programs\Python\Python[version]`. Right click the address bar at the top, and select "Copy address as text". Now right click "This PC" in the left pane, and select "Properties". Click on "Advanced system properties". Then click on "Environment variables".

You will see two boxes; click on "Path" in the lower box (System variables), then click "Edit" below the box. Click on the "New..." button under the lower box. Do [Ctrl]-V to past in the address you copied earlier. Now click "Okay" a lot.

Close the command line, and open a new one, and verify Python is installed as above. It gets easier from now on!


# Install Django

Back at the command line, you should now be able to install Django:
```
python -m pip install Django
```
If that does not work, you may need to install PIP first - I have had people say this is the case on Linux. I suggest you follow the instructions [here](https://pip.pypa.io/en/stable/installation/) to resolve that, and then try to install Django again.


# Run QEditor

With Django installed, go to the folder you unzipped QEditor into, and then run it:
```
cd [whatever folder you unzipped into]
python manage.py runserver
```
Now open up your browser, and go to http://localhost:8000. You should see a welcome page, with a link to the editor. Click the link, and check it works okay.


# Install QuestJS

If you try to play the game, it will not work yet. You need to add the QuestJS files. These are not included as they get updated separately. If a new version of QuestJS comes out, this software does not get updated, but you can download the new version and install the files just the same

QuestJS can be found here:
https://github.com/ThePix/QuestJS

Click on the Code button (kind of middle-right), and select "Download Zip" from the drop-down, just as you did with QEDitor. Unzip the file, and then you need to copy across three folders - "assets", "lang" and "lib" - from there to the "quest/static/edit/" folder. 

![image](https://github.com/ThePix/QEditor/assets/9852110/dce73400-94d9-4ff5-b118-4b3e7dfc05bc)

You should then be able to play your game from the editor.


# Super-user

This is optional, but you can make yourself a superuser!
```
python manage.py createsuperuser
```
This will allow you to go to the database admin page. One possible reason to do that is to delete an item, another is to move an item out of a location that no longer exists. 



