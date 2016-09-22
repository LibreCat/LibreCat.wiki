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

### award: manage librecat awards
```
librecat award [options] list
librecat award [options] add <FILE>
librecat award [options] get <id>
librecat award [options] delete <id>
```

### department: manage librecat departments
```
```

### project: manage librecat projects
```
```

### publication: manage librecat publications

```
librecat publication [options] list
librecat publication [options] get <id>
librecat publication [options] add <FILE>
librecat publication [options] delete <id>
```

### queue: show job queue status
```
```

### store: manage librecat stores

List stores
```
librecat store [options] list [recursive]
```

Retrieve a store
```
librecat store [options] get <key> [<file>]
```

Add a new store specified by an id and a configuration file
```
librecat store [options] add <key> <file>
```

Delete a store
```
librecat store [options] delete <key> <file>
```

Purge a store
```
librecat store [options] purge <key>
```

Export store to a zip file
```
librecat store [options] export <key> <zip>
```

Import a store from a zipped file
```
librecat store [options] import <key> <zip>
```

Store a thumbnail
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
List users
```
librecat user [options] list
```

Add users from a YAML file
```
librecat user [options] add <FILE>
```

Retrieve a user from LibreCat storage
```
librecat user [options] get <id>
```

Delete a user from LibreCat storage
```
librecat user [options] delete <id>
```

### worker: manage librecat worker processes
```
librecat worker [options] <worker> start|stop|restart|status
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


