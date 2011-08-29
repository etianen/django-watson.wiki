Getting started with django-watson
==================================

To install django-watson, follow these steps:

#   Checkout the latest django-watson release and copy or symlink the `src/watson` directory into your `PYTHONPATH`.
#   Add `'watson'` to your `INSTALLED_APPS` setting.
#   Run the command `manage.py syncdb`.
#   Run the command `manage.py installwatson`.
#   Run the command `manage.py buildwatson`.

If you're using [south][] in your project, then it's even easier! Just follow steps 1 and 2, then run `manage.py migrate watson` to comlete your installation.

[south]: http://south.aeracode.org/
    "South - intelligent schema and data migrations for Django projects"


Registering models with django-watson
-------------------------------------

If you want to use django-watson to search your models, then you first need to tell it which models it should include in it's indexes. To do this, simply call `watson.register()` for each of the models you want to index:

```python
import watson

watson.register(YourModel)
watson.register(YourOtherModel)
```

Once you've registered your models with django-watson, run the command `manage.py buildwatson` to register any existing models in you database. From now on, any additions, creations or deletions you make will automatically applied, so this command only needs to be run whenever you add a new model to django-watson.

For more information about registering models with django-watson, please visit the [registering models wiki page].

[registering models wiki page]: https://github.com/etianen/django-watson/wiki/registering-models


Searching for models
--------------------

You can search for any registered models using the `watson.search` method:

```python
search_results = watson.search("Your search text")

for result in search_results:
    print result.title, result.url
```

For more information about searching for models with django-watson, please visit the [searching models wiki page].

[searching models wiki page]: https://github.com/etianen/django-watson/wiki/searching-models


More information
----------------

*   [Registering models](https://github.com/etianen/django-watson/wiki/registering-models)
*   [Searching models](https://github.com/etianen/django-watson/wiki/searching-models)
*   [Sites using django-watson](https://github.com/etianen/django-watson/wiki/sites-using)