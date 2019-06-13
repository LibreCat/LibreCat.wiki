Adding or changing a field in LibreCat requires quite a few steps. The field definitions are defined in a few places:

* config/schema.yml  - defines the validation rules for a field
* config/forms.yml   - defines in which forms these fields need to be visible and in what order
* config/local.*.yml - defines the translation of field names in the supported languages
* config/store.yml   - defines the search indexes in this field
* views/backend/generator/fields - defines the HTML representation of the field in the input form

Apart from these configuration files above, these fields also end up in front-end, MODS, DC, etc which also need to be configured (this will not be part of the current documentation).

In the documentation below we explain a bit the process to add a new field to LibreCat. At the end of the process below a new `foobar` will be added to the cataloging interface and made searchable in the database.

To start adding a new `foobar` field to a local installation a [[Layer | Layers]] directory needs to be defined to contain a local `config` and `views` directory. The example below shows the layout of this new directory:

    $ cd ${HOME}/LibreCat
    $ cat layers.yml
    - my-org
    $ mkdir -p my-org/config my-org/lib my-org/public my-org/views/backend/generator/fields

First, we define the validation rules for the `foobar` field in the file `my-org/config/schema.yml`:

```(yaml)
_prefix:
  schemas:

publication:
    properties:
        foobar:
          type: string
          minItems: 0
          description: "foobar"
```

Next, we need to define how this field ends up in the catalog part of LibreCat. In the example below the `foobar` will be added after the `publication` field. We need to add the new fields in  the  `forms.field_order.basic_fields` parameter to do that (to delete a field form the interface, it as to be deleted from the `forms.field_order` list). Also this field will only be made available in the `journal_article` form. Here is the content of the file 
`my-org/config/forms.yml`:

```(yaml)
_prefix:
  forms:

field_order:
  basic_fields:
    - document_type
    - bi_doctype
    - doi
    - translator
    - author
    - editor_solo
    - corporate_editor_solo
    - department
    - project
    - research_group
    - supervisor
    - applicant
    - author_secondary
    - title
    - alternative_title
    - publication
    - foobar
    - editor
    - corporate_editor
    - edition
    - place
    - publisher
    - year
    - year_extern
    - publication_date
    - application_date_number
    - publication_date_number
    - defense_date
    - series_title_volume
    - series_title
    - issue
    - page
    - volume_issue_page
    - report_number
    - publication_identifier
    - urn
    - publication_status
    - publication_status_language
    - email
    - abstract
    - language
    - original_language
    - ddc
    - jel
    - keyword
    - pacs_class
    - msc_class
    - ccs_class
    - conference.divider
    - conference.name
    - conference.location
    - conference.start_date
    - conference.end_date
    - conference.date
    - ipc
    - external_id
    - link
    - nasc
    - genbank
    - popular_science
    - quality_controlled
    - popular_science_quality_controlled
    - ubi_funded
    - message
    - locked

publication_types:
    journal_article:
        fields:
            basic_fields:
                foobar:
                    label: "Foobar"
```

*Remark: The example above shows how to add a field with a single value. For multivalued fields other templates need to be written and the configuration `forms.array_field` needs to be set.*

Next, we add two locale files that translate the names for these fields in German and English. The file `my-org/config/locale.de.yml`:

```(yaml)
_prefix:
  locale:
    de:

forms:
    journal_article:
        field:
            foobar:
                label: "Foo bar"
                label_short: "F.B."
                placeholder: "Bla bla bla field"
```

The file `my-org/config/locale.en.yml`:

```(yaml)
_prefix:
  locale:
    en:

forms:
    journal_article:
        field:
            foobar:
                label: "Foo bar"
                label_short: "F.B."
                placeholder: "Bla bla bla field"
```

Next, we add the field to a search index. This is defined in the `my-org/config/store.yml` file:

```(yaml)
_prefix:
  store:

search:
    options:
        bags:
          publication:
            cql_mapping:
                indexes:
                    foobar:
                      op:
                        '=': true
                        '<>': true
                      field: 'foobar'
                      description: "foobar index"
```

To create the HTML input for this field a generator template need to be created. The HTML below can be used as a stub for a simple free text input field. Create the file `my-org/views/backend/generator/fields/foobar.tt`:

```(html)
<div class="row innerrow">
  <div class="col-md-2 hidden-xs hidden-sm">
    <label for="id_foobar">
      [% h.loc("forms.${type}.field.foobar.label") %]
    </label>
    {% IF fields.basic_fields.foobar.mandatory OR fields.supplementary_fields.foobar.mandatory %}<span class="starMandatory"></span>{% END %}
  </div>
  <div class="col-md-10">
    <div class="row innerrow">
      <div class="form-group col-md-10 col-xs-11">
        <div class="input-group sticky{% IF fields.basic_fields.foobar.mandatory OR fields.supplementary_fields.foobar.mandatory %} mandatory{% END %}">
          <div class="input-group-addon hidden-lg hidden-md">[% lf.$type.field.foobar.label_short || lf.$type.field.foobar.label %]</div>
          <input type="text" name="foobar" id="id_foobar" value="[% foobar || lf.$type.field.foobar.defaultvalue | html %]" placeholder="[% h.loc("forms.${type}.field.foobar.placeholder") %]" class="sticky form-control{% IF fields.basic_fields.foobar.mandatory OR fields.supplementary_fields.foobar.mandatory %} required{% END %}"{% IF fields.basic_fields.foobar.readonly OR fields.supplementary_fields.foobar.readonly %} readonly="readonly"{% END %}>
          <div class="input-group-addon"></div>
        </div>
      </div>
    </div>
  </div>
</div>
```

These new field generators can be made active by generating all the forms and restarting the LibreCat application:

    $ bin/librecat generate forms

For a complete example, see the `devel/layers-example` directory in the LibreCat installation.
