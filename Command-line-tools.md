There are two command line toolset for LibreCat:

* LibreCat own command line tools
* Catmandu

## Catmandu
You can find more information about Catmandu's commands in the following places:

* [Catmandu documentation](http://librecat.org/Catmandu/#command-line-client)
* [Command line client Cheat Sheet](http://librecat.org/Catmandu/#command-line-client-cheat-sheet)
* [Introduction at Catmandu blog](https://librecatproject.wordpress.com/2014/12/01/day-1-getting-catmandu/)
* [Data Munging Tools in Preparation for RDF: Catmandu and LODRefine](http://journal.code4lib.org/articles/11013) by Christina Harlow at The Code4Lib Journal Issue 30, 2015-10-15

All Catmandu commands are available as LibreCat commands. E.g.

``` 
catmandu convert YAML to JSON < data.yml
```

Is the same as 

```
librecat convert YAML to JSON < data.yml
```

**It is adviced to use the `librecat` version of all commands**. LibreCat [[Configuration]] and [[Layers]] are automatically available using the `librecat` version of all Catmandu commands.

## LibreCat
The `librecat` command take place in `bin/librecat` file. You can add this file to your path, or specify a path such as `bin/librecat ...`.  

    $ cd ${HOME}/LibreCat
    $ bin/librecat
    $ bin/librecat help

### audit: manage audit messages

See [[Audit | Audit-messages]] for more information on activation of audit messages

Lists all audit records. Optional provide a record id
```
librecat audit list [<record-id>]
```

Get the details for one audit record.
```
librecat audit get <audit-id>
```

### department: manage librecat departments

Lists all department records. Optional provide a CQL query
```
librecat department list [<cql-query>]
```

Export all department records as YAML. Optional provide a CQL query
```
librecat department export [<cql-query>]
```

Add new department record(s) from a YAML file. This command apply validation as well (while similar Catmandu command `export` does not). 
```
librecat department add <FILE>
```

Retrieves a department record by its identifier.
```
librecat department  get <id>
```

Deletes a department record by its identifier.
```
librecat department delete <id>
```

Validate the content of a import YAML file, and report any errors.
```
librecat department valid <FILE>
```

### project: manage librecat projects

Lists all project records. Optional provide a CQL query
```
librecat project list [<cql-query>]
```

Adds new project record(s) from a YAML file.  This command apply validation as well (while similar Catmandu command `export` does not).
```
librecat project add <FILE>
```

Retrieves a project record by its identifier.
```
librecat project get <id>
```

Deletes a project record by its identifier.
```
librecat project delete <id>
```

Validate the content of a import YAML file, and report any errors.
```
librecat project valid <FILE>
```

### publication: manage librecat publications
Lists all publication records. Optional provide a CQL query
```
librecat publication list [<cql-query>]
```

Export all publication records as YAML. Optional provide a CQL query
```
librecat publication export [<cql-query>]
```

Retrieves a publication record in YAML format by its identifier. 
```
librecat publication get <id>
```

Retrieves a historical publication record in YAML format by its identifier and version number 
```
librecat publication get --version <version> <id>
```

Retrieves a the previous version of publication record in YAML format by its identifier
```
librecat publication get --previous-version <id>
```

Retrieves all versions of publication record in YAML format by its identifier
```
librecat publication get --history <id>
```

Adds new publication record(s) from a YAML file. This command apply validation as well (while similar Catmandu command `export` does not).
```
librecat publication add <FILE>
```

Deletes a publication record by its identifier.
```
librecat publication delete <id>
```

Validate the content of a import YAML file, and report any errors.
```
librecat publication valid <FILE>
```

List all files for a record <id> or CQL query.
```
librecat publication files <id> | <cql-query>
```

Update the file metadata by providing a TSV (tab delimited file) with changes.
```
librecat publication files <FILE>
```

List all files that have an expired embargo date.
```
librecat publication embargo
```

Create a TSV file with file changes that will update the embargo date for expired files.
This file needs to be uploaded using the `librecat publication files` command.
```
librecat publication embargo update
```

### queue: show job queue status
```
librecat queue
```

### file_store: manage librecat file stores

A file store is the place where uploaded files are places. Each record can have a container for one of more files.

Lists containers.
```
librecat file_store list [recursive]
```

Retrieves a containers or a in a container file by its identifier.
```
librecat file_store get <key> [<file>]
```

Adds a new file to a container specified by the container id and path to the file.
```
librecat file_store add <key> <file>
```

Deletes a file from a container.
```
librecat file_store delete <key> <file>
```

Purges the container.
```
librecat file_store purge <key>
```

Exports container to a zip file.
```
librecat a file_store export <key> <zip>
```

Imports a container from a zipped file.
```
librecat file_store import <key> <zip>
```

Stores a thumbnail for a file
```
librecat file_store thumbnail <key> <file>
```

Options:
* `-?`, `-h`, `--help` print a usage screen
* `--store STR` specify store name
* `--file_store STR` store class
* `--file_opt KEY=STR...` store options
* `--tmp_dir STR` specify a temporary directory
* `--zip STR` zipper
* `--unzip STR` unzipper

### schema: list JSON validation schemas in use

Lists all JSON schemas available.
```
librecat schema list
```

View the JSON schema for for document type.
```
librecat schema get <document_type>
```

Generte a Markdown documentation table for the JSON schema.
```
librecat schema markdown
```

### user: manage librecat users
Lists user records. Optional provide a CQL query
```
librecat user list [<cql-query>]
```

Export user records as YAML. Optional provide a CQL query
```
librecat user export [<cql-query>]
```

Adds new user record(s) from a YAML file.
```
librecat user add <FILE>
```

Retrieves a user record.
```
librecat user get <id>
```

Deletes a user record from LibreCat storage.
```
librecat user delete <id>
```

Validate the content of a import YAML file, and report any errors.
```
librecat user valid <FILE>
```
### worker: manage librecat worker processes

Starts worker(s).
```
librecat worker <worker> start
```

Stops worker(s).
```
librecat worker <worker> stop
```

Restart worker(s).
```
librecat worker <worker> restart
```

Retrieves the status of worker(s).
```
librecat worker <worker> status
```

Examples:

```
librecat worker mailer start --workers 2 --supervise
librecat worker mailer stop --workers 2 --supervise
```

Options:
* `-?` `-h` `--help`   print this usage screen
* `--pid-dir STR`
* `--workers INT` sets the number of workers
* `--supervise`

### queue: view the job queue status

Show the job queue status
```
librecat queue
```
## generate: create HTML forms

Generate forms is the command to build all the HTML forms from field templates. Using all definitions in the configuration file `config/forms.yml` the templates in:

* `views/backend/generator`
* `views/admin/generator`

will be transformed into templates in:

* `views/backend/forms`
* `views/admin/forms`

When there are changes in the `config/forms.yml` or the `generator` templates, then the `bin/generate_forms.pl` command needs to be executed to regenerate all forms:

```
$ librecat generate forms
[/opt/librecat-ugent/views/backend/forms]
Generating /opt/librecat-ugent/views/backend/forms/dissertation.tt
Generating /opt/librecat-ugent/views/backend/forms/expert/dissertation.tt
.
{snip}
.
Generating /opt/librecat-ugent/views/backend/forms/expert/journal_article.tt
Generating /opt/librecat-ugent/views/backend/forms/book_chapter.tt
Generating /opt/librecat-ugent/views/backend/forms/expert/book_chapter.tt
[/opt/librecat-ugent/views/admin/forms]
Generating /opt/librecat-ugent/views/admin/forms/edit_project page
Generating /opt/librecat-ugent/views/admin/forms/edit_department page
Generating /opt/librecat-ugent/views/admin/forms/edit_research_group page
Generating /opt/librecat-ugent/views/admin/forms/edit_account page
Generating /opt/librecat-ugent/views/admin/forms/edit_award page
```