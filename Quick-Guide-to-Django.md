There are plenty of guides out there, but this might get you going. Django is a framework for a web server. It accepts incoming HTTP requests and passes back an HTTP response. All the tricky networking stuff goes on behind the scenes so we never have to worry about it. The only three things we need to worry about is routing, views and models.

### Routing

Routing is analysing the request URL and deciding what is going to handle it (by URL, I mean just the bit after the domain name, so after "http://" and then after the next "/"). In this project, "quest" is the master app, and the file quest/urls.py gets first crack at dealing with the URL. If the URL starts "edit", it is passed to edit/urls.py to handle, and this in turn passes the request to the correct function in views.py.

### Views

A view is a function that is passed a request object, does stuff, and returns a response. If the user submitted data in a form, that will be in request.POST, but otherwise you can ignore the request.

The function will also get passed the id of the object, if applicable, and in that case the fist thing to do is grab the actual object out of the database. The is usually done with get_object_or_404 - if the object is not found it will throw a 404 error for us.

You might want to update the object or do other things here, before creating a `context` dictionary, which is just a container for data to pass to a template (each key will be available as a variable in the template).

The HTTP response is created with `render`, which takes the name of a template and the context. Alternatively, you can return a redirect response with `redirect`.

Templates are mostly just HTML files, but you can insert tags into them to access the data you provided in `context`. You can also use functions called template tags.

### Models

A Django model is a Python class that corresponds to a table in the database. Models are defined in the file models.py, and their definitions start by setting up the fields in the table.

```
class MetaAttr(models.Model):
    name = models.CharField(max_length=20)
    display_name = models.CharField(max_length=20)
    advanced = models.BooleanField(default=False)
    page = models.ForeignKey(MetaPage, on_delete=models.CASCADE)    
```

These are also used to define database migrations by the way; that is, Django will create migrations that will generate new tables based on what you have here.

You use the "objects" attribute of the class to access the database (unless you already have an instance of it).

```
MetaAttr.objects.all()
MetaAttr.objects.create(page=home_page, name='Examine')
MetaAttr.objects.get(name=name, category=category)
MetaAttr.objects.all().delete()
```

#### Many-to-one

Meta-attributes belong to a page; this defines the tab they appear on on the web page. This relationship is defined in the bottom line above, where it says ForeignKey. It is known as a many-to-one relation because there are (potentially) many meta-attributes to one page; a common feature of databases.

In the database, each MetaAttr object has a page_id field, which stored the id of the page it belongs to. Once set up you can use the attribute pretty much as though it is just a normal assignment

```
ma = MetaAttr(page=my_page)
print('belongs to ' + ma.page.name)
ma.page = my_other_page
```

If you want all the meta-attributes for a page, you use the set, which is a query, so you also need `all()`.

```
atts = my_page.metaattr_set.all()
```
