The MetaAttr class is a Django model. These objects define the attributes available for objects.

They are not the attributes themselves, that is the [QAttr](QAttr); they are the data about the attribute. 

_For example, an item has an "alias" attribute. The details of what an alias attribute is (as opposed to the actual value) is in the MetaAttr._

A MetaAttr belongs to a [MetaPage](MetaPage), determining which tab it is shown on. It has a category, which should match that of the MetaPage.

MetaAttr objects are set up by the `kick_start` function, using in data in `META_ATTRS` (in the file quest_data.py). META_ATTRS is a dictionary of dictionaries of dictionaries. The top level has an entry for each category: 'sttg', 'regn', 'room', 'item', 'exit'. Each of those dictionaries has an entry for each MetaPage. Each of these dictionaries has an entry for each MetaAttr.

These entries are tuples - because when I started there was little to them. The tuples have data:

* name: As used by QuestJS
* display_name
* advanced: Boolean
* attr_type: The three-letter code of the MetaAttrType
* rules: These work the same as for [MetaPage](MetaPage)
* help_text: Brief comment for users
* return_type ('scr' only): A string, not currently used
* params ('scr' only): A string, not currently used
* options_as_string ('chc' only): Can be either a list or a dictionary (gets converted to string in `kick_start`)


Some methods

* get_type(): Gets the associated MetaAttrType
* to_type(s): Converts the given string to the right type, using the MetaAttrType's `from_db` function.
* get_help_text()
* options(): Returns the options_as_string as a list (only applicable to "chc")
* get(name, category): Static method that returns a MetaAttr (or throws an error)

