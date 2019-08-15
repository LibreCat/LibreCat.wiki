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

Enter the Oscar installation directory and build all Per dependencies:

```
$ cd /opt/librecat-oscar
$ carton
```

Generate all forms:

```
make generate
```

## Prerequisites

Before doing any upgrade steps, please consult the changes in the files below. The new **Oscar** installation contains support for **ElasticSearch 6.x** (Do not use ElasticSearch 7.x in LibreCat as it is not supported by now). Alas, there are many incompatible changes with previous ElasticSearch implementations. We try in the following steps to make the number of required changes to a minimum.

### Catmandu.local.yml

Copy the `config/catmandu.local.yml` from `/opt/librecat-nora` to `/opt/librecat-oscar` and edit the local settings.
Update the `default_facets` in your `/opt/librecat-oscar/config/catmandu.local.yml` file by copying the section from the `/opt/librecat-oscar/config/catmandu.local.yml-example` file (which is renamed to `facets.publication`).

When you didn't change any of the fields in the `default_facets`, then you are ok and can skip the rest of this section.

When you did define local facets, or changed how the default facets behaved, then read on.

**Important** changes for the `default_facets` field:

- The field name has changed: it is now `facets.publication` instead of `default_facets`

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
facets:
  publication:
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
facets:
  publication:
    year:
      terms:
        field: 'year'
        size: 20
        order: {_key: desc}
```

- any facet `regex` option need to be replaced by `include` and is anchored by default. This option shows only facet values that matches a specific regular expression. E.g.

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
facets:
  publication:
    my_subject:
      terms:
        field: 'year'
        size: 20
        include: 'alice|bob|charly'
```

- any facet `all_terms` option becomes `min_doc_count: 0`. With this option one can show all the values of a facet.
- any facet `facet_filter` options are replaced by nested aggregation. This is only important when you define 
facets in Perl code. E.g.:

```
facets => {
    co_author => {
        terms => {field => 'author._id', exclude => [$person->{_id}]},
        facet_filter => {term => {'author._id' => $person->{_id}}},
    }
}
```

becomes:

```
aggs => {
    co_author => {
        filter => {term => {'author._id' => $person->{_id}}},
        aggs => {
            filtered_co_author => {
                terms => {field => 'author._id', exclude => [$person->{_id}]},
        }
    }
}
```

See https://github.com/LibreCat/LibreCat/issues/579 for detailed changes in facets and search Perl code.

### Store.yml

There are many configuration changes in the `/opt/librecat-oscar/config/store.yml` file. 

When you didn't change any of the `store.yml` or don't have any *local facets*, then you are ok and you can skip the rest of this section.

When you did made local changes to the `default_facets` or added local indexed or stored fields, then read on.

**Important** changes for the `store.yml` file:

- The `include_in_all` option in `index_mapping` doesn't work anymore. One needs to create an `all` index and `copy_to` this new `all` field for every index entry. E.g.

```
all:
  type: text
title:
  type: text
  copy_to: all
year:
  type: text
  copy_to: all
```

This `all` field also needs to be added to the `cql_mapping` field:

```
cql_mapping:
  default_index: basic
  indexes:
    basic:
      field: all
```

- All `{type: string}` in the `mapping` sections need to be replaced with `{type: text}`
- All `{type: string, index: not_analyzed}` in the `mapping` sections need to be placed with `{type: keyword}`
- When you created a **local facet** you need to add the `fielddata: true` option in the field `mapping`
- All `{type: multi_field}` need to be changed into a more general syntax. E.g.

```
funder:
   type: multi_field
   fields:
     funder: {type: string}
     exact: {type: string, analyzer: name}
```

becomes:

```
funder:
   type: text
   fields:
     exact: {type: text, analyzer: name}
```

By default the `funder` is of type `text` but the `funder.exact` will have another `name` analyzer.

- only real booleans are accepted, replace `store: 1` or `store: yes` by `store: 'true'`, etc
(**quotes are needed because perl has no boolean type**).

- remove the `_id` field from your mapping if you still have it in there.

See https://github.com/LibreCat/LibreCat/issues/579 for detailed changes in facets and search Perl code.

### Local controllers

When you didn't change any of the Perl code of the controllers, then you are ok and you can skip the rest of this section.

When you did made local changes to the local Perl code, then read on.

**Important** changes for the local Perl code:

- `$hits->{facets}` is now `$hits->{aggregations}`
- aggregations are collected into buckets
- translating a simple terms facet is straightforward:

```
for my $term (@{$hits->{facets}{organizations}{terms}}) {
    print $term->{term};
    print $term->{count};
}
```

becomes

```
for my $term (@{$hits->{aggregations}{organizations}{buckets}}) {
    print $term->{key};
    print $term->{doc_count};
}
```

See https://github.com/LibreCat/LibreCat/issues/579 for detailed changes in facets and search Perl code.

## ElasticSearch

Stop the current ElasticSearch daemon and upgrade your local ElasticSearch installation to version 6.0 or better. 

https://www.elastic.co/downloads/

See [[Sample-ElasticSearch-init.d-script]] for a sample init.d script on CentOS 6 installations. Consult your
local system administrator before any ElasticSearch installation in a production system.

## Initialise the index and reindex the data

Go to your new Oscar installation `/opt/librecat-oscar` and initalise and reindex all your data.

```
$ cd /opt/librecat-oscar
$ ./index.sh init
$ ./index.sh reindex
```

## Legacy routes

The following routes (URLs) were deprecated and are not anymore available in the Oscar installation:

- http://yourhost/ **publication** /<id>
- http://yourhost/ **data** /<id>

These routes are all now only available via:

- http://yourhost/ **record** /<id>

To keep supporting the old URLs, add these lines to your Apache VHost configuration:

```
<VirtualHost *:80>
  ...
  RewriteEngine on
  RewriteRule ^/data/(.*) http://yourhost/record/$1 [R]
  RewriteRule ^/publication/(.*) http://yourhost/record/$1 [R]
  ...
</VirtualHost>
```

## Data Migration

The new installation requires some data migration.

a. Backup your publication data first:

```bash
$ bin/librecat publication export > publications.yml
```

b. Do the necessary data conversion:

First, create a file `oscar.fix` with the following content:

```bash
reject all_match(status, deleted)
move_field(accepted, has_accepted_license)
move_field(cc_license,license);
move_field(data_reuse_license,license);
lookup(license, license_update.csv, delete: 1)
```

Second, create a file `license_update.csv` with the following content:

```csv
old,new
PDDL,pddl_1_0
ODC-By,odc-by_1_0
ODbL,odbl_1_0
cc_0,cc_0_1_0
cc_by,cc_by_4_0
cc_by_sa,cc_by_sa_4_0
```
Now, run the following command for the data conversion:

```bash
$ catmandu convert YAML to YAML --fix oscar.fix  < publications.yml >licenses.yml
```

c. Finally, validate and add your data: 

```bash
$ bin/librecat publication valid licenses.yml
$ bin/librecat publication add licenses.yml
```

## Update the startup scripts

Update the paths to the new installation directory in your local `/etc/init.d` scripts (or startup system of choice).

Update the paths to the new installation directory for your local cron scripts.

## Start system

Start LibreCat and the workers (need *root* privileges):

```
# /etc/init.d/librecat start
# /etc/init.d/librecat-workers start
```

Start all cron scripts (need *root* privileges):

```
# /etc/init.d/crond start
```


