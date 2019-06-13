LibreCat has a feature called "layers" which enables LibreCat installations to override the builtin templates, configuration files, Perl modules and static files.

By default there is only one layer, the stock LibreCat application (e.g. installed in `${HOME}/LibreCat`).

To create add local templates, settings and static files, create in the main LibreCat installation a new file configuration `layers.yml` which contains the path(s) to one or more directories with local settings:

    $ cd ${HOME}/LibreCat
    $ cp layers.yml-example layers.yml

The `layers.yml` contains a list of directories to search for extra configuration settings:
 
    $ cat layers.yml
    - /opt/librecat-myorg

    $ mkdir -p /opt/librecat-myorg/views
    $ mkdir -p /opt/librecat-myorg/public
    $ mkdir -p /opt/librecat-myorg/config
    $ mkdir -p /opt/librecat-myorg/lib

LibreCat will now first search for templates in the `/opt/librecat-myorg/views` folders for static files in the `/opt/librecat-myorg/public` folder, etc. If the file isn't found in one of the layers directories it will be searched
in the main installation directory.

The file naming conventions in the layers directories are the same as
in the main LibreCat installation.

One of the files that could be placed in a local `config` directory using the 'Layers' feature is `config/catmandu.local.yml`:

    $ cd ${HOME}/LibreCat
    $ cp config/catmandu.local.yml-example /opt/librecat-myorg/config/catmandu.local.yml
    
All the configuration parameters in `/opt/librecat-myorg/config/catmandu.local.yml` have now preference over
parameters defined in any of the `${HOME}/LibreCat/config` files.

When you need local changes to the OAI-PMH and SRU settings, then the main `config.yml` file needs to be copied
to the local layer:

    $ cd ${HOME}/LibreCat
    $ cp config/config.yml /opt/librecat-myorg/config.yml

When using a local `config.yml`, then make sure the LibreCat startup scripts (hint: `etc/librecat.initd`) are
edited and have a correct `LIBRECAT_LAYERS` environmental variable (See: [[Deployment CentOS6 (1.X.X)]] for details).
