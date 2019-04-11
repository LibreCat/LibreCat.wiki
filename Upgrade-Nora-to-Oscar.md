Please follow the steps below to upgrade your **Nora** installation (version 1.X.X) to a **Oscar** installation (version 2.X.X).

Stop the LibreCat web frontend and workers (need *root* privileges):

```
# /etc/init.d/librecat stop
# /etc/init.d/librecat-workers stop
```

Stop all cron scripts (need *root* privileges):

```
# /etc/init.d/crond stop
```

Install the **Oscar** installation into a **separate directory** from the Nora installation and follow the installation instructions. We assume there are now two installations available on your server:

   * `/opt/librecat-nora` - the **Nora** installation
   * `/opt/librecat-oscar` - the **Oscar** installation

### Catmandu.local.yml

Copy the `config/catmandu.local.yml` from `/opt/librecat-nora` to `/opt/librecat-oscar` .

Update the `default_facets` in your `/opt/librecat-oscar/config/catmandu.local.yml` file by copying the section from the `/opt/librecat-oscar/config/catmandu.local.yml-example` file.

**Important** changes for the `default_facets` field:

- the `fields` array should be replaced with `field`. E.g.

```
default_facets:
  open_access:
     terms: 
       fields: ['oa']
       size: 1
```

becomes:

```
default_facets:
  open_access:
     terms: 
       field: oa
       size: 1
```

- the `order: 'reverse_term'` becomes `order: {_key: desc}`. E.g.:

```
default_facets:
   year:
      terms:
        field: 'year'
        size: 100
        order: 'reverse_term'
```

becomes:

```
default_facets:
   year:
      terms:
        field: 'year'
        size: 20
        order: {_key: desc}
```

- any facet regex options need to be replaces by `include` and is anchored by default. E.g.

```
default_facets:
   my_subject:
      terms:
        field: 'year'
        size: 20
        regex: '^alice|bob|charly$'
```

becomes:

```
default_facets:
   my_subject:
      terms:
        field: 'year'
        size: 20
        include: 'alice|bob|charly'
```

See https://github.com/LibreCat/LibreCat/issues/579 for detailed changed in facets and search issues.

### Store.yml

There are many configuration changes in the `/opt/librecat-oscar/config/store.yml` file. When you have changed the default LibreCat ElasticSearch settings or added own search fields in a local layer, please consult the guidelines in https://github.com/LibreCat/LibreCat/issues/579 to update the configuration. 

When you didn't touch the default LibreCat settings, then nothing needs to be done.
