To add or change factes, the following files should be edited:

- `catmandu.local.yml` - the field `default_facts` provides a listing of all facets that need to be searched in Elastic Search
- `features.yml` - a listing of templates that need to be used to create a facet
- `locale.[en|de|..].yml` - field `facets` the I18N translations that need to be used for the facet
- `store.yml` - field field` - search.options.index_mappings.publication` should contain the facet field.
- `views/facets/{facet}.tt` - the template HTML definition of the facet.

### catmandu.local.yml

The field `default_facets` contains a listing of the facets to be queries with Elastic Search.

```
{facet_name}:
  terms:
     field: {el_index_field}
     size: {num_of_results}
     order: {field_order}
```

where:

- *facet_name* : the name of the facet
- *el_index_field* : the name of an CQL index as defined in `store.yml`
- *num_of_results* : the number of facets results that need to be displayed (only when the facet count > 0)
- *field_order* : optional, the ordering of the results (e.g. `reverse_term`)

### features.yml

The `facets` fields in this file provided hints how the facets results should be displayed.

```
facets:
  - template : {facet_template_file}
    facet: {facet_name}
    min: {min_terms}
```

where:

- *facet* : the name of the facet
- *facet_template_file* : the template to use to create a facet display
- *min_terms* : don't display facets with less results than min_terms (default: 2)

### store.yml

The CQL configuration for the field

