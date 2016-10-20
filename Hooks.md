Hooks are Perl modules that extend or change the way how publications are managed in the LibreCat application. When creating, updating, deleting, returning, publishing publications one or more 'Hook' modules can be called that change the way how publications are stored, or execute all kind of side effects (sending emails, registering publications at external systems etc).

These hooks are configured in the configuration file `config/hooks.yml`:

```(yaml)
---
hooks:
  publication-update:
   before_fixes: []
   after_fixes:
       - 'LibreCat::Hook::new_research_data_email'
       - 'LibreCat::Hook::new_research_data_datacite'
```

In the example above, somewhere in the LibreCat code a `publication-update` hook is defined. Every time before publication gets updated, all the Perl modules in `before_fixes` get a chance to inspect the record to be updated. And after the record has been updated, all the Perl modules in `after_fixes` are executed with the new record as input. In the example, the hooks are used to send emails and register records at DataCite after updating a record. 

LibreCat installations can add their own hooks by adding new Perl modules and changing the configuration file. It is very much advised to use a [[Layer | Layers]] for all local changes to the LibreCat installation.

In the example below, we assume a [[Layer | Layers]] directory has been created in `/opt/librecat-myorg`. Create a new 'hooks.yml' to overwrite the default one:

```(bash)
$ cd  /opt/librecat-myorg/config
$ cat hooks.yml
---
hooks:
  publication-update:
   before_fixes: []
   after_fixes:
       - 'LibreCat::Hook::new_research_data_email'
       - 'LibreCat::Hook::new_research_data_datacite'
       - 'LibreCat::Hook::testing'
```

To create a `testing` hook a new Perl module should be created in the `lib/LibreCat/Hook` directory in the layer:

```(bash)
$ cd /opt/librecat-myorg/lib/LibreCat/Hook
$ cat testing.pm
```

```(perl)
package LibreCat::Hook::testing;

use Catmandu::Sane;
use LibreCat::App::Helper;
use Dancer qw(:syntax);
use Catmandu;
use Moo;

sub fix {
    my ($self, $data) = @_;

    h->log->debug("entering testing() hook");
    
    {...put here your code ...}
    $data;
}

1;
```

When starting the LibreCat application with the layers activated, then after every update of a publication the code in `testing.pm` will be executed.