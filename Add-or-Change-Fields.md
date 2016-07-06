The metadata schema supported by LibreCat is defined in the `catmandu.schemas.yml` file (at the time of writing it is available only in the `dev` branch).

If you want to add new fields of overwrite existing one you can do that in the `catmandu.local.yml` or your custom `catmandu.[your custom name].yml` file. Since the schema definition is hierarchical, you have to point to the appropritate place in the structure, and you have to define the full branch. Here is the basic usage:

```yml
schemas:
  properties:
    author:
     ... // existing settings
     ... // new settings
```

Lets see a concrete example. Here is the definition of the _author_ field (in `catmandu.schemas.yml` file):

```yml
    author:
      type: object
      properties:
        first_name: &hn
          type: string
          minLength: 1
        last_name: *hn
        full_name: *hn
```

Note #1: in yml `&` means a referenceable section and `*` means reference. Here `&hn` defined as string type with minimal length as 1 character, and both `last_name` and `full_name` have the same settings.
Note #2: at the top of the file there is an important information

```yml
_prefix:
schemas:
```

It means that all the settings in the file lives under the `schemas` prefix. We have to reference it in our new setting.

We would like to add a new field: id.

```yml
schemas:
  properties:
    author:
      properties:
        first_name: &hn
          type: string
          minLength: 1
        last_name: *hn
        full_name: *hn
        id:
          type: integer
          minimum: 0
```

As it happens with other configuration files the LibreCat configuration mechanism reads in all configuration files in alphabetical order, so if you choose to use a custom configuration file, be sure that it will be listed as the last file in an alphabetical listings. To test whether your changes are the one LibreCat finally respect (and your settings are not overwritten by another file), you can use the following command line command:

```bash
catmandu config to YAML
```

It lists all the configuration, and you can check your new setting.