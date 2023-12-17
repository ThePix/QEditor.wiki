A MetaAttrType is a class for objects that define how different attribute types work. The behavior is stored in lambdas, so this is not a Django model. Instead, the instances are stored in a list, MetaAttr.TYPE_CHOICES.

* code: A three (or two) letter identifier
* name: A name
* widget: The HTML code for the widget; either a string or a lambda
* default: The default value, defaults to empty string
* big_widget: If True, should be laid out in HTML as a big widget (eg text area rathr than text field)
* from_db: A lambda that converts from a string in the databse to the correct type; defaults to `lambda x, attr:x`
* from_http: A lambda that converts from a string in the HTTP response to the correct type; defaults to `lambda x, attr:x`
* to_js: A string or lambda that gives this attribute in JS code; defaults to `'"*value*"'`
* help_text: Optional text that gets appended to the attribute specific help text.
* ignore_for_js: If True, this attribute is skipped when outputting to JS.

MetaObjectAttrType is a sub-class of MetaAttrType, specifically for object attributes.