### The LibreCat directory tree

* **bin** - command line tools
 * *app.pl* - the start script for the LibreCat website
 * *authentication.pl* - a script to test the authentication mechanisms of LibreCat
 * *generate_forms.pl* - uses the *catmandu.forms.yml* configuration file to generate form in views/admin/forms and views/backend/forms
 * *librecat* - a command line tool to manage publications, users, file and more
* **config** - LibreCat configuration files. All these files are read into memory and merged. The filenames are used to group related configuration options, but these option could be written in any [...].yml file.
* **data** - default directory where uploads are stored (see: catmandu.files.yml for the configuration)
* **devel** - sample data and mysql tables
* **environments** - Perl [Dancer](https://metacpan.org/pod/Dancer) configurations to use in a development or production environment
* **etc** - initd and httpd configuration files required when deploying LibreCat in production environments
* **fixes** - [Catmandu](https://metacpan.org/pod/Catmandu) fix routines that should be applied to records when exporting or importing data
* **lib** - the main LibreCat application code
   * **App** - LibreCat controller for the Dancer web application
   * **LibreCat** - LibreCat backend API
   * **Catmandu** - Catmandu extensions (which need to live in the Catmandu:: namespace)
   * **Template** - Template Toolkit extensions (which need to live in the Template:: namespace)
* **local** - all local Perl dependencies managed by [Carton](https://metacpan.org/pod/Carton)
* **public** - static html files, images, and JavaScript
* **t** - Perl test scripts
* **views** - Perl [Template Toolkit](https://metacpan.org/pod/Template) HTML templates
 * **admin**
    * **forms** - HTML forms used in the admin interface
    * **generator** - HTML templates that used to generate the admin/forms
 * **backend**
    * **forms** - HTML form used for cataloging publications
    * **generator** - HTML templates that used to generate the backend/forms
* *app.log* - log4perl log file
* *boot.sh* - script to start the LibreCat web server
* *cpanfile* - all CPAN dependencies
* *config.yml* - Dancer configuration file
* *layers.yml-example* - Layers configuration example
* *index.sh* - script to create sample records in the LibreCat databases

### Configuration files

LibreCat configuration options are set in the `config/[...].yml` files for all Perl modules and the `config.yml` for the Dancer application. 

All `config/[...].yml` files are merged when used in Perl applications. It makes no difference if configurations are stored in one or the other  `config/[...].yml` file. One can overwrite existing configurations using three methods:

1. Create a catmandu.local.yml file. This will be read after all other configurations are loaded.
2. Create a [...].yml file with a name that gets alphabetically sorted last. E.g. zzzz.yml
3. **Recommended**: use the [[Layers]] feature and put all local configuration changes in a separate new `config` directory.

For instance, if the `foo.yml` file contains:

    ---
    foo:
      bar:
       test: 123
       name: Librecat

And the `zzz.yml` file contains:

    ---
    foo:
      bar:
        test: 456
        rest: 789

Then, as a result of the merging process, the Perl modules will see as configuration options:

    ---
    foo:
      bar:
        test: 456
        rest: 789
        name: Librecat

It is easy to add and change configuration options this way, it can be hard to delete an option. To see
the result of the merging process use the `bin/librecat config` command:

    $ bin/librecat config

Or, if you prefer a YAML output:

    $ bin/librecat config to YAML

A special key '_prefix' can be used in configuration files to ease the burden of typing very deep paths. These
two configuration files are equivalent:

    ---
    my:
     deep:
       path: 1234
       test: 5678

and
 
    ---
    _prefix:
       my: 
        deep:
    path: 1234
    test: 5678