The metadata schema supported by LibreCat is defined in the `catmandu.schemas.yml` file (at the time of writing it is available only in the `dev` branch).

If you want to add new fields of overwrite existing one you can do that in the `catmandu.local.yml` or your custom `catmandu.[your custom name].yml` file. Since the schema definition is hierarchical, you have to point to the appropritate place in the structure, and you have to define the full branch. Here is an example:

```yml
schemas:
  properties:
    author:
     ... // existing settings
     ... // new settings
```