LibreCat has a feature called "layers" which enables LibreCat installations to override the builtin templates, configuration files, Perl modules and static files.

By default there is only one layer, the stock LibreCat application (e.g. installed in `${HOME}/LibreCat`).

To create add local templates, settings and static files, create in the main LibreCat installation a new file configuration `layers.yml` which contains the path(s) to one or more directories with local settings:

    $ cd ${HOME}/LibreCat
    $ ls -ld layers.yml
    -rw-r--r--. 1 vagrant vagrant 22 Sep 13 14:19 layers.yml

The `layers.yml` contains a list of directories to search for extra settings
 
    $ cat layers.yml
    - /opt/librecat-myorg
    $ mkdir -p /opt/librecat-myorg/views
    $ mkdir -p /opt/librecat-myorg/public
    $ mkdir -p /opt/librecat-myorg/config
    $ mkdir -p /opt/librecat-myorg/lib

LibreCat will now first search for templates in the `/opt/librecat-myorg/views` folders for static files in the `/opt/librecat-myorg/public` folder, etc. The file naming conventions in the layers directories are the same as
in the main LibreCat installation.

