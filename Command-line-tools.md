There are two command line toolset for LibreCat:

* Catmandu
* LibreCat's own command line tool

## Catmandu
You can find more information about Catmandu's commands in the following places:

* [Catmandu documentation](http://librecat.org/Catmandu/#command-line-client)
* [Command line client Cheat Sheet](http://librecat.org/Catmandu/#command-line-client-cheat-sheet)
* [Introduction at Catmandu blog](https://librecatproject.wordpress.com/2014/12/01/day-1-getting-catmandu/)
* [Data Munging Tools in Preparation for RDF: Catmandu and LODRefine](http://journal.code4lib.org/articles/11013) by Christina Harlow at The Code4Lib Journal Issue 30, 2015-10-15

## LibreCat
The `librecat` command take place in `bin/librecat` file. You can add this file to your path, or specify a path such as `bin/librecat ...`.  

    $ cd ${HOME}/LibreCat
    $ bin/librecat
    $ bin/librecat help

### award: manage librecat awards
Lists all award records.
```
librecat award list
```

Adds new award record(s) from a YAML file. This command apply validation as well (while similar Catmandu command `export` does not).
```
librecat award add <FILE>
```

Retrieves an award record by its identifier.
```
librecat award get <id>
```

Deletes an award record by its identifier.
```
librecat award delete <id>
```

Validate the content of a YAML import file, and report any errors.
```
librecat award valid <FILE>
```

### department: manage librecat departments

Lists all department records.
```
librecat department list
```

Adds new department record(s) from a YAML file. This command apply validation as well (while similar Catmandu command `export` does not). 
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

Lists all project records.
```
librecat project list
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
Lists all publication records.
```
librecat publication list
```

Retrieves a publication record in YAML format by its identifier. 
```
librecat publication get <id>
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

### queue: show job queue status
```
librecat queue
```

### store: manage librecat stores

Lists stores.
```
librecat store [options] list [recursive]
```

Retrieves a store by its identifier.
```
librecat store [options] get <key> [<file>]
```

Adds a new store specified by an id and a configuration file.
```
librecat store [options] add <key> <file>
```

Deletes a store.
```
librecat store [options] delete <key> <file>
```

Purges a store.
```
librecat store [options] purge <key>
```

Exports store to a zip file.
```
librecat store [options] export <key> <zip>
```

Imports a store from a zipped file.
```
librecat store [options] import <key> <zip>
```

Stores a thumbnail.
```
librecat store [options] thumbnail <key> <file>
```

Options:
* `-?`, `-h`, `--help` print a usage screen
* `--store STR` specify store name
* `--file_store STR` store class
* `--file_opt KEY=STR...` store options
* `--tmp_dir STR` specify a temporary directory
* `--zip STR` zipper
* `--unzip STR` unzipper

### user: manage librecat users
Lists user records.
```
librecat user [options] list
```

Adds new user record(s) from a YAML file.
```
librecat user [options] add <FILE>
```

Retrieves a user record.
```
librecat user [options] get <id>
```

Deletes a user record from LibreCat storage.
```
librecat user [options] delete <id>
```

### worker: manage librecat worker processes

Starts worker(s).
```
librecat worker [options] <worker> start
```

Stops worker(s).
```
librecat worker [options] <worker> stop
```

Restart worker(s).
```
librecat worker [options] <worker> restart
```

Retrieves the status of worker(s).
```
librecat worker [options] <worker> status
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


