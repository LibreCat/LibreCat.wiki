LibreCat has a feature called layers which enables to override the builtin templates and static files.
By default there is only one layer, the stock LibreCat application.

Here's how to configure your own custom layer:

    layers:
       - local
       - .

LibreCat will now first search for templates in the `local/views` or `local/templates` folders and for static files in the `local/public` folder.

The dot signifies the base or root application.

Layers can be stacked on top of each other:

    layers:
       - extraspecial
       - special
       - .
