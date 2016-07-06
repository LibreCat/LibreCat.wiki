The metadata schema supported by LibreCat is defined in the `catmandu.schemas.yml` file (at the time of writing it is available only in the `dev` branch).

If you want to add new fields of overwrite existing one you can do that in the `catmandu.local.yml` or your custom `catmandu.[your custom name].yml` file. Since the schema definition is hierarchical, you have to point to the appropritate place in the structure, and you have to define the full branch. Here is an example:

```yml
schemas:
  properties:
    author:
     ... // existing settings
     ... // new settings
```

As it happens with other configuration files the LibreCat configuration mechanism reads in all configuration files in alphabetical order, so if you choose to use a custom configuration file, be sure that it will be listed as the last file in an alphabetical listings. To test whether your changes are the one LibreCat finally respect (and your settings are not overwritten by another file), you can use the following command line command:

```bash
catmandu config to YAML
```