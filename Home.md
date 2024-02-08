This Wiki is to explain the inner workings of the editor. If you are using the editor to create games use the help files included.


### Objective

The software's purpose is to facilitate building interactive fiction, and more specifically to allow the user to create a game using the [QuestJS game system](https://github.com/ThePix/QuestJS/wiki). QuestJS runs in the browser, the game comprising a master file, index.html, and a number of linked files, including several JavaScript files. All data is stored as JavaScript code, for example like this:

```javascript
createItem("me", PLAYER(), {
  loc:"lounge",
  synonyms:['me', 'myself'],
  examine: "Just a regular guy.",
})

createRoom("lounge", {
  desc:"The lounge is boring, the author really needs to put stuff in it.",
})
```

All objects are collections of attributes, which can vary between them, can be strings, numbers, functions, collections, etc. and can alo vary between games.


### Architecture

The system uses a web server, with data stored in a SQLite database. Users interact with it via their browser.

The web server runs on the user's device, and is set up so it can only be accessed from that device. This means there are no costs to me (or the user) running the server, though there is some basic set up to do.


### Python/Django

The system is written in Python, using the Django framework. The advantage of Python/Django is the simplicity of getting it up and running, and the ease of database access. I did try building it in JavaScript, using Node.js, which would mean the editor was in the same language as the game engine, but database access is very awkward because of having to wait for the result, and there are various packages required making setting up rather more involved.


### SQLite Database

It uses a simple SQLite database - the default for Django. Django hides all the SQL, so this is transparent to the developer. The only [point of interest is that the file db.sqlite3 should be backed up by users occasionally.


### File system

At the top level, there are only two files of note. The manage.py file is Django itself - you can that to start the server, run tests, etc. It is not modified. The second is the database file, db.sqlite3.

_The "quest" folder:_ Django uses a kind-of top level, which is called "quest" in this instance, and has site-wide settings, and kind-of bottom level that is more specific and you could have several of, in this case there is just one called "edit". Thus, when an HTTP request comes in, quest/urls.py is consulted first, and then it is passed to the right section, and site-wide settings are in quest/setting.py.

_The "edit" folder:_ This is where most of the code is.

The views.py file holds a number of functions that respond to HTTP requests and return an HTML page. It uses classes defined in models.py, as described later. The urls.py file matches a URL request to a function in views.py.

The the admin.py file just registers models for the admin system, while apps.py just sets the name of the section. Obviously tests.py has the unit tests. All of these six files are standard to Django, but modified to the application.

The util.py file has some functions used by models.py, while quest_data.py has a load of initialisation data.

There are also several sub-folders. The migrations folder has database migrations, and can generally be ignored - Django just sorts it out. The help folder has on-line help, in markdown format (a work in progress). The static/edit folder contains static files - the CSS file, but also the support files for QuestJS. The templates/edit folder has the HTML templates, while templatetags defines functions that can be used in templates.

### Models

Django uses a "model" to represent a record/table in the database, and the model definition is used internally to set up the database table. 

A QuestJS object can have any number of attributes, making it difficult to store in a standard database, which needs pre-defined table columns. The solution here is to store the attributes in a table of their own, with the value (as a string) and links to the object and to some meta-data about the attribute type. The class for that is [QAttr](QAttr).

A Quest object is defined by an object of a class call [QObject](QObject). All QAttr objects belong to a QObject.

A Quest game is defined by an object of a class call [QGame](QGame). All QObject objects belong to a QGame. This allows the database to potentially handle several games at once, though at present the web server is not capable of doing so.

The meta-data for an attribute is in [MetaAttr](MetaAttr). This records the name of the attribute, a description and a type. Every QAttr belongs to a MetaAttr.

Each attribute meta-data has itself meta-data about the type of attribute; this is its MetaAttrType, and is held in an array internally, rather than the database. Every MetaAttr has a [MetaAttrType](MetaAttrType). The MetaAttrType includes functions to convert the value, and these are stored as lambdas so cannot be stored in the database. There are further methods for saving the attribute as JavaScript and converting from HTTP.

MetaAttr instances that store objects use a sub-class of MetaAttrType called MetaObjectAttrType.
    
_Suppose we have an item that is a hat. That object has an alias, "your hat". The alias is stored in a QAttr that has the value, "your hat", with a link to the item and a link to a MetaAttr for the "alias" attribute. The MetaAttr has an attr_type which is "str", indicating that this attribute is handled as a string of up to 50 characters._

Each MetaAttr belongs to a [MetaPage](MetaPage); a page corresponds to a section in the editor.


### Categories

QObjects, MetaPages and MetaAttrs all have categories, which is the type of object it is.

* _regn:_ A region - just a way to help organise locations
* _room:_ An object that is a location, should have a "region" attribute linking it to a regn
* _exit:_ An exit, should have a "dest" attribute linking it to a room (these need some wrangling to convert!)
* _item:_ An object that is an item, could have a "loc" attribute linking it to a room or to another object (such as a container), but may not
* _sttg:_ Represents the settings; attributes here will apply to the "settings" in the game
    
There should only be one sttg object per games.
    
Note that items and locations are handled as quite distinct things, even though in the final game they are all the same thing. I think this helps to keep things simple for users, without any real drawback. When I have items that can be entered I have found it better to have two different objects; one an item that can be examine from outside, the other the location that the player goes into.
    


# To-Do List

Some areas for improvement

* Export facility, with versioning and options for play vs beta
* Better script support. Should be possible to check code if we know what the parameters are. Use Blockly?
* Responses (in the QuestJS sense) - used by ask/tell, reactions and other things
* Easy way to add custom attributes
* Better styling, including icons for links on home page
* Better testing, in particular for views.py
* Multiple game handling
* Use Push API (https://developer.mozilla.org/en-US/docs/Web/API/Push_API) and JSON/XMLHttp to update pages
* Import from Quest 5
* Import from QuestJS

    