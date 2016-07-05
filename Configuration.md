### The LibreCat directory tree

* bin - command line tools
* data - default directory where uploads are stored (see: catmandu.files.yml for the configuration)
* devel - sample data and mysql tables
* environments - Perl [Dancer](https://metacpan.org/pod/Dancer) configurations to use in a development or production environment
* etc - initd and httpd configuration files required when deploying LibreCat in production environments
* fixes - [Catmandu](https://metacpan.org/pod/Catmandu) fix routines that should be applied to records when exporting or importing data
* lib - the main LibreCat application code
* local - all local Perl dependencies managed by (Carton)[https://metacpan.org/pod/Carton] 
* public - static html files, images, and JavaScript
* t - Perl test scripts
* views - Perl [Template Toolkit](https://metacpan.org/pod/Template) HTML templates
 * admin
    * forms - HTML forms used in the admin interface
    * generator - HTML templates that used to generate the admin/forms
 * backend
    * forms - HTML form used for cataloging publications
    * generator - HTML templates that used to generate the backend/forms
* catmandu.[...].yml - LibreCat configuration files. All these files are read into memory and merged. The filenames are used to group related configuration options, but these option could be written in any catmandu.[...].yml file.