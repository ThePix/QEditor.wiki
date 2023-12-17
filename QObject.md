QObject is a Django model.

QObjects belong to one QGame. They have a category; they can be a room, an item, a region, a settings container or an exit. They can have many QAttr instances.

Some methods:

* create_exit(destination, direction, exit_type = 'Simple'):
* set_attr(name, value): Set the named attribute with the given value. Creates a new QAttr if necessary.
* get_attr_as_s(name): Gets the value of the named attribute as a string.
* get_attr(name): Gets the value of the named attribute as the appropriate type.
* to_js(): Gets a string; the JS code for this object. If it is not a room, item or settings, this is an empty string.
* exit_to_js(): Gets a string; the JS code for this object on the basis that it is an exit. If it is not an exit, this is an empty string.
* list_templates(): Gets a string list of templates for the item. 
* get_contents(attr_name='loc', category='item'): Get an object list of objects of the given category that have this as the `attr` attribute - by default any item at this location.
* has_contents(attr_name='loc'): Returns True if the object contains at least one item
* room_list(self): Just get_contents, but rooms in a region
* update(data, page):  Updates attributes of the object. Used by the view, so data here is the dictionary representing the HTTP POST.
* get_special_widget(name): Certain attributes need special HTML code, and this is handled here. Currently this is item list and exits.
* expanded: This is a property that allows us to save whether the object is expanded or collapsed (via the "expended" MetaAttr). A property so it can be easily access in the Django template.








