Integration with Django's built in admin interface
==================================================

django-watson can be used to turbo-charge your admin interface by bringing full text capabilities to your built-in search.

To add django-watson's powerful search to your admin site, simply register your models with a subclass of `watson.SearchAdmin`.

```python
import watson

class YourModelAdmin(watson.SearchAdmin):

    search_fields = ("title", "description",)  # A tuple of model fields to index.
     
admin.site.register(YourModel, YourModelAdmin)
```

You can also use `watson.SearchAdmin` as a mixin with other specialized admin classes:

```python
class YourModelAdmin(YourBaseModelAdmin, watson.SearchAdmin):
    
    search_fields = ("title", "description",)
```

The admin integration maintains it's own set of search indexes, so it won't interfere with any models that you register for your frontend code.