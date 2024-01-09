# QEditor

This Wiki is to explain the inner workings of the editor. If you are using the editor to create games use the help files included.

### Python/Django

The system is written in Python, using the Django framework. The advantage of Python/Django is the simplicity of getting it up and running, and the ease of database access. I did try building it in JavaScript, using Node.js, which would mean the editor was in the same library as the game engine, but database access is very awkward because of having to wait for the result, and there are various packages required making setting up rather more involved.


### Models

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
    
    