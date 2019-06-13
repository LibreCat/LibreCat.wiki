## File Store Backend

File Stores are used in LibreCat to store uploaded files. The location of the store is configured in the file 'config/files.yml'.

    filestore:
        default: &filestore_settings
            package: Simple
            options:
              root: data/file_uploads

By default LibreCat will use the <tt>LibreCat::FileStore::Simple</tt> implementation of a file store. This implementation
provides an easy file based storage of uploads in the directory 'date/file_uploads'. The directory tree is
created based on the record identifier of the associated publication. For instance, all files for publication
12345 are stored in the directory <tt>data/file_uploads/000/012/345</tt>.

It is possible to upload files using other filestore implementations. As a demonstration LibreCat provides an
implementation in the [BagIt](https://en.wikipedia.org/wiki/BagIt) format or into a [FedoraCommons 3](http://fedorarepository.org/) database. BagIt containers add support for checksums to files. The 'catmandu.files.yml' contains an example of such a configuration. To use for instance the 'BagIt' implementation, overwrite the <tt>filestore.default</tt> settings:

    filestore:
        default: &filestore_settings
            package: BagIt
            options:
              root: data/bag_uploads

LibreCat provides command line tools to access the file store. To see all records that contain file uploads
use the <tt>file_store list</tt> command:

    $ bin/librecat file_store list
    000000002                                   2   1323228 2016-07-05T14:13:18  2016-07-05T14:13:18
    000000005                                   2   1323228 2016-07-05T14:33:45  2016-07-05T14:33:45

In the example above record with id *000000002* has two files with a total size of '1323228' bytes. To view
all files for one record use the <tt>file_store get</tt> command:

    $ bin/librecat file_store get 000000002
    key: 2
    created: Tue Jul  5 14:13:18 2016
    modified: Tue Jul  5 14:13:18 2016
    #files: 2
    application/pdf                            1174241  2016-07-05T14:13:18 183589768.pdf
    image/png                                   148987  2016-07-05T14:13:18 thumbnail.png

Files can be added with the <tt>file_store add</tt> command. In the example below the file <tt>cpanfile</tt> will be added to the file store container with id <tt>000000002</tt>:

    $ bin/librecat file_store add 000000002 cpanfile
    key: 2
    created: Fri Jul 15 12:20:30 2016
    modified: Fri Jul 15 12:20:30 2016
    #files: 3
    application/pdf                            1174241  2016-07-05T14:13:18 183589768.pdf
    application/octet-stream                      3110  2016-07-15T12:20:30 cpanfile
    image/png                                   148987  2016-07-05T14:13:18 thumbnail.png

To view the content of a file use the <tt>file_store get</tt> command with the name of the file:

    $ bin/librecat file_store get 000000002 cpanfile
    ... {content} ...

File can be deleted with the <tt>file_store delete</tt> command and the entire container can be deleted with the <tt>file_store purge</tt> command.

## Publication File Metadata

When changing the content of a FileStore container, the metadata records aren't updated. Adding or deleting
files to the container will not change the database, nor will they be visible in the web interface.

To keep the container in sync with the web interface a listing of files need to be uploaded into the database.
This can be done with the 'publication files' command and a YAML file containing the files and metadata that needs to be added to the metadata record:

    $ cat files.yml
    ---
    id: 000000002
    access_level: open_access
    relation: main_file
    embargo: NA
    file_name: 183589768.pdf
    ...
    ---
    id: 000000002
    access_level: open_access
    relation: main_file
    embargo: NA
    file_name: cpanfile

At a minimum the YAML file needs to contain the <tt>id</tt> and <tt>file_name</tt> of the files that need to be added
to the metadata record. All the field that can be set are:

* **id** - record identifier
* **file_name** - file name
* **file_size** - number of bytes
* **checksum** - MD5 checksum
* **access_level** - file access (open_access,local,closed,request)
* **content_type** - MIME type of the file
* **creator** - creator of the file
* **relation** - relation of the file to the record (see [[Data-schema#publication]])
* **embargo** - embargo period (or NA to delete the embargo)
* **embargo_to** - access_level to set after embargo period (or NA to delete embargo_to field)
* **title** - title of the file (or NA to delete the title)
* **description**  - short description of the file (or NA to delete the description)
* **request_a_copy** - allow request a copy for this file
* **date_created** - creation date of the file
* **date_updated** - update date of the file

Given this file the metadata record will be updated with the <tt>publication files</tt> command:

    $ bin/librecat publication files files.yml

When updating the record all previous stored values will be overwritten if they are different from the provided
YAML file. If files weren't previously available in the record, they will be added. Also an automatic regeneration
of the record thumbnails will be triggered by this command.

To get a YAML file for all records with file uploads use the 'publication files' command without a file argument:

    $ bin/librecat publication files
    ---
    id: 000000002
    access_level: open_access
    relation: main_file
    embargo: NA
    file_name: 183589768.pdf
    ...
    ---
    id: 000000002
    access_level: open_access
    relation: main_file
    embargo: NA
    file_name: cpanfile

To see the YAML listing for a single publication use the 'publication files' command with a record identifier:

    $ bin/librecat publication files 000000002
    ---
    id: 000000002
    access_level: open_access
    relation: main_file
    embargo: NA
    file_name: 183589768.pdf
    ...
    ---
    id: 000000002
    access_level: open_access
    relation: main_file
    embargo: NA
    file_name: cpanfile

## Upload files to the FileStore and metadata record using CSV

There is also CSV support in both the `librecat file_store` and `librecat publication file` commands. To create a CSV file for a FileStore container use the 'store --csv get' command:

    $ bin/librecat file_store --csv get 000000002
    id       	file_name        access_level   relation  embargo
    000000002    183589768.pdf
    000000002    cpanfile

Or, the the 'file_store --csv list' to get a CSV file for all containers:

    $ bin/librecat file_store --csv list
    id	file_name	access_level	relation	embargo
    000000002	183589768.pdf
    000000002	cpanfile
    000000005	183589768.pdf
    002737386	cpanfile
    002737386	iconen.png
    002737386	new ODS JC Assenede.jpg
    002737396	README.rtf

In all FileStore CSV listings the access_level, relation and embargo fields aren't filled out. They are only available in the metadate store. These fields are provided as a template to be added by hand (if they need to be changed).

The output of these `file_store` command can be imported to the metadata record using the `librecat publication file` command:

    $ bin/librecat publication file --csv /tmp/import.csv

Using this command the metadata records for the records `000000002`, `000000005` and `002737386` will be updated. Any metadata updates to files will be merged with **exisiting** data found in the record. New added files in the CSV will be **added** to the metadata record. It is not possible to **delete** files from the record in this way, the `librecat publication file` will fail with a message like:

```
FATAL - cowardly refusing to delete `camel.fix` from 2737388 at /opt/librecat/local/lib/perl5/App/Cmd.pm line 468.
```