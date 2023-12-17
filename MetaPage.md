A MetaPage is a Django model that brings together attributes on a tab on the web page. It has some fields that determine what is displayed.

* name: Used interally
* alias: Name used on the web page
* help link
* help text
* category: the page is only an option for objects of this category
* rules: further limit when the page is
* home: a Boolean, there should be one home page for each category

The rules attribute is a string of space separated rules. Each rule is an attribute name an equals sign and a value. They can be prefixed with @ to indicate an attribute of settings, rather than the object itself, and ! to indicate not equal. If both are present, ! must be before @.

```
takeable=True                                        # show if takeable is true for this object
@advanced=True                                       # show if advanced is true for settings
!npc=True                                            # show if npc is NOT true for object
!@conversations=askabout !@conversations=simple      # show if conversations is NOT "askabout" and also NOT "simple" for settings
```