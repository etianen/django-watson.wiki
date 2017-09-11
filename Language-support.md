# Language support

It's possible to support many languages using the PostgreSQL database backend.

In your settings.py file, add the following setting:

``` py
WATSON_POSTGRES_SEARCH_CONFIG = "pg_catalog.english"
```

You can view a list of supported languages by typing `\dF` into your `psql` shell. Common languages include:

* `pg.catalog.danish`
* `pg.catalog.dutch`
* `pg.catalog.english`
* `pg.catalog.finnish`
* `pg.catalog.french`
* `pg.catalog.german`
* `pg.catalog.hungarian`
* `pg.catalog.italian`
* `pg.catalog.norwegian`
* `pg.catalog.portuguese`
* `pg.catalog.romanian`
* `pg.catalog.russian`
* `pg.catalog.spanish`
* `pg.catalog.swedish`
* `pg.catalog.turkish`