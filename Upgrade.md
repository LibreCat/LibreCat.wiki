When working with a GitHub clone of the LibreCat code at regular intervals new features and bug fixes might be added to the code base. The following steps provide some hints to bring your local installation up to date.

Pull in the latest changes to the LibreCat code:

    $ cd ${HOME}/LibreCat
    $ git pull

To check if all the Perl dependencies are still up-to-date run the 'carton' command:

    $ carton

There might be changes to the HTML forms. They can be recreated using the `generate forms` command:

    $ bin/librecat generate forms

The department display on the public website can be recreated with the `generate departments` command:

    $ bin/librecat generate departments

Check the 'catmandu.local.yml-example' file for any new configuration options that need to added your 'catmandu.local.yml' file.

Restart the workers to provide the them the most recent code updates

    $ bin/librecat queue stop
    $ bin/librecat queue start