QAttr is a Django model. Each instance is an attribute of an object, and belongs to that object and a MetaAttr instance. It also has a value which is stored as a string, but could represent a number, a list, an object, etc.

If has two methods. The `get_value` method returns the value in the correct type, using the magic of the MetaAttr.

the `to_js` methods returns the value in the form of JS code, again using the magic of the MetaAttr.