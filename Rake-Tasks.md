# OneclickReferNET Engine Rake Tasks

## Load Database

To load all tables from the ReferNET database, run:

```
rake oneclick_refernet:load:database
```

This will take a while, and if any errors are encountered, the changes will be rolled back.

The following tasks are run when you run ```load:database```:

These four tasks load the 4 database tables from ReferNET, catching any errors and rolling back changes as needed. At the end, the new changes will NOT yet be confirmed.
```
rake oneclick_refernet:load:categories
rake oneclick_refernet:load:sub_categories
rake oneclick_refernet:load:sub_sub_categories
rake oneclick_refernet:load:services
rake oneclick_refernet:load:all (short-hand for the above 4 tasks)
```

Once all 4 tables are loaded successfully, confirms the changes (and removes the old tables):
```
rake oneclick_refernet:load:confirm
```

Alternatively, you can run ```rake oneclick_refernet:load:reject``` to undo the loading of all tables, if they haven't been confirmed yet.

After all tables have been loaded and confirmed, the following tasks are run to fill out the details:
```
rake oneclick_refernet:load:service_descriptions
rake oneclick_refernet:translate:all (translate:categories and translate:services)
```


## Load Database on Sunday

This task checks if it's Sunday, and if so it runs `load_database`. This is useful because Heroku does not allow scheduling tasks at less frequent intervals than daily.

```
rake oneclick_refernet:load_database_on_sunday
```

## Translate

```rake oneclick_refernet:translate:all``` creates translations for all refernet tables. Run automatically after database is loaded.

## Prepare Keyword Search

```rake oneclick_refernet:prepare_keyword_search``` invokes the sunspot reindex task, preparing the database to be searchable by keyword.
