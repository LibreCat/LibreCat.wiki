The following steps provide some hints to upgrade an existing LibreCat installation.

Download and unzip the lastest LibreCat release from https://github.com/LibreCat/LibreCat/releases

    $ unzip LibreCat-x.x.x.zip
    $ cd LibreCat-x.x.x

To check if all the Perl dependencies are still up-to-date run the 'carton' command:

    $ carton

There might be changes to the HTML forms. They can be recreated using the `generate forms` command:

    $ bin/librecat generate forms

The department display on the public website can be recreated with the `generate departments` command:

    $ bin/librecat generate departments

Check the 'catmandu.local.yml-example' file for any new configuration options that need to added your local (layer) 'catmandu.local.yml' file.

Check the `layers.yml` file and point it to your local [[Layer | Layers (1.X.X)]].

Restart the workers to provide the them the most recent code updates:

    $ bin/librecat queue stop
    $ bin/librecat queue start