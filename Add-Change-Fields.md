Adding or changing a field in LibreCat does requires quite a few steps. The field definition are defined in a few places:

* config/schema.yml  - defines the validation rules for a field
* config/forms.yml   - defines in which forms these fields need to be visible and in what order
* config/local.*.yml - defines the translation of field names in the supported languages
* config/store.yml   - defines the search indexes in this field
* views/backend/generator/fields - defines the HTML representation of the field in the input form
* Apart from these configurations, these fields also end up in front-end, MODS, DC, etc which also need to be configured.

In the documentation below we explain a bit the process to add a new field to LibreCat. At the end of the process below a new `foobar` will be added to the cataloging interface and made searchable in the database.