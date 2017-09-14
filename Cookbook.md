# Introduction

  This is the LibreCat cookbook it includes some nifty tricks you can do with the command line interface of LibreCat (and sometimes Catmandu)


## Start Catmandu without having it's executable on the `PATH`

  Sometimes it is desired to use Catmandu on the command line, even if there is no executable on the `PATH` or the path to the executable isn't known. This might be the case if `cpanm` doesn't leads to an installation where wrapper scripts aren't copied to a directory that isn't searched for executables. [Mac Ports](https://www.macports.org/) based `cpanm` has this behaviour. Then you need to call perl, load the right module and pass a method call, like:
```
perl -MCatmandu::CLI -e "Catmandu::CLI->run()"
```

After this you can pass arguments. If you use long arguments (like `--host`) make sure you have an space ` ` between the argument name ant it's contents, not a equal sign `=`.

## Show the LibreCat configuration 

```(bash)
$ bin/librecat config
```

Use the `to YAML --fix <FIX>` option to select which parts of the configuration you want to see.

Show only the configuration about the `backup` store:

```(bash)
$ bin/librecat config to YAML --fix 'retain(store.backup)'
```

Show only the configuration about the departement JSON schema:

```(bash)
$ bin/librecat config to YAML --fix 'retain(schemas.department)'
```

Show only the hooks that have a value (with help of the `vacuum` fix):

```(bash)
$ bin/librecat config to YAML --fix 'vacuum(); retain(hooks)'
```

## Delete an ElasticSearch index

In the example below, we will delete the `publication` index.

First, check how many documents there are in the `publication` index:

```(bash)
$ bin/librecat count search --bag publication
18
```

Delete, the `publication` index:

```(bash)
$ bin/librecat delete search --bag publication
```

Check again how many documents are indexed:

```(bash)
$ bin/librecat count search --bag publication
0
```

## Reindex one ElasticSearch index

In the example below, we will reindex the `publication` ElasticSearch index by copying all documents
from the backend MySQL `backup` store to the `search` store.

```(bash)
$ bin/librecat copy -v backup --bag publication to search --bag publication
copied 18 objects
done
```

Check that we have 18 objects:

```(bash)
$ bin/librecat count search --bag publication
18
```

## Drop and reindex all ElasticSearch indexes

When changing the ElasticSearch schema it might me necessary to recreate the complex index. The script `index.sh` can drop all data and the schema in ElasticSearch and recreate the index:

```(bash)
$ ./index.sh reindex
```

## Check ElasticSearch Index

Display how ElasticSearch indexes are configured:

```(bash)
$ curl "http://localhost:9200/librecat" | catmandu convert JSON to YAML | less
```

## Create a CSV list with all titles in the database

We can extract the titles from the `backup` or `search` store:

```(bash)
$ bin/librecat export backup --bag publication to CSV --fix 'retain(title)'
title
"Function of glutathione peroxidases in legume root nodules"
"Regime change at a distance: Austria and the Southern Netherlands following the war of the Spanish succession, 1716-1725"
"Bibliography of pragmatics online: 13th release, updated and expanded"
"Empowering children through labelling in social networks: illusion or solution?"
...
```

This will provide the same data:

```(bash)
$ bin/librecat export search --bag publication to CSV --fix 'retain(title)'
title
"Function of glutathione peroxidases in legume root nodules"
"Regime change at a distance: Austria and the Southern Netherlands following the war of the Spanish succession, 1716-1725"
"Bibliography of pragmatics online: 13th release, updated and expanded"
"Empowering children through labelling in social networks: illusion or solution?"
...
```

## Import one, more, many CrossRef records 

Fetch one CrossRef record by providing a DOI to the `librecat publication fetch` command:

```(bash)
$ bin/librecat publication fetch crossref 10.1371/journal.pone.0169754 > /tmp/data
```

Fetch more CrossRef records by creating a file with DOI-s and feeding it via `xargs` to `librecat publication fetch` command:

```(bash)
$ cat /tmp/doi.txt
10.1039/9781782623762-00349
10.1080/09553002.2016.1227107
10.1016/j.dsr.2016.12.007
10.1371/journal.pone.0169754
$ xargs -n 1 -a /tmp/doi.txt bin/librecat publication fetch crossref > /tmp/data
```

Fetch many CrossRef record and keeping the CrossRef interactions nice (not many per second) by using the `pv` command.

```(bash)
$ sudo yum install pv
$ xargs -n 1 -a /tmp/doi.txt | pv -qL 10 | xargs -n 1 bin/librecat publication fetch crossref > /tmp/data
```

Increase 10 to something bigger to have a faster interaction with CrossRef.

Add these publications to LibreCat with the 'librecat publication add' command:

```(bash)
$ bin/librecat publication add /tmp/data
added 379
added 380
added 381
added 382
```

## Import one, more, many Web of Science records 

- Login to Web of Science
- Select the records you want to import
- Select 'Save to Other File Formats' from the 'Save to' menu
- Select Record Content: 'Full Record Content' and File Format: 'Plain Text'
- Save the records on to your LibreCat server

Convert the records with the 'librecat publication fetch' command:

```(bash)
$ bin/librecat publication fetch wos /tmp/savedrecs.txt > /tmp/data
```

Add the converted records to LibreCat:

```(bash)
$ bin/librecat publication add /tmp/data
added 383
added 384
added 385
```

## Import BibTeX records

Some digital libraries including [MathSciNet](http://www.ams.org/mathscinet/index.html) have download options for BibTeX records. To import these records into LibreCat, convert to YAML first

```
$ bin/librecat convert BibTeX to YAML --fix fixes/bibtex_mapping.fix < my_bib.bib > my_bib.yaml
```

and then add it to LibreCat

```
$ bin/librecat publication add my_bib.yaml 
```

Unfortunately, the underlying [Catmandu module](https://github.com/LibreCat/Catmandu-BibTeX) [does not support encoding or decoding of special characters](https://github.com/LibreCat/Catmandu-BibTeX/issues/3). Instead, use reference managers such as Zotero. Import and export your `bib` file to cope with this problem.

## Add German, French, Swedish, ... sorting options to the ElasticSearch database

**warning** to do these steps **all** the data in the ElasticSearch index needs to be reindexed

German sorting is different than Swedish sorting or French sorting for that matter. ElasticSearch schemas can be configured for language specific sorting rules by installing the ICU plugin.

```(bash)
sudo /usr/share/elasticsearch/bin/plugin install elasticsearch/elasticsearch-analysis-icu/2.7.0
```

With the ICU plugin in place and the ElasticSearch server restarted, new schema settings can be created using the file `config/store.yml`. Around line 880, the language settings for sorting and collation can be configured:

```(yaml)
my_language:
  type: icu_collation
  language: de
  country: DE
```

This filter needs to be added to the custom filter section above. For instance:

```(yaml)
tag:
  type: custom
  tokenizer: keyword
  filter: [lowercase, my_language]
```

All the data needs to be reimported into the ElasticSearch index to put this into effect. See also "**Drop and reindex all ElasticSearch indexes**"

## Add extra CPAN modules to the installation

First you need to create an extra `cpan` file next to the one provided with the installation and include the modules you 
need:

```
$ cat cpanfile.local
requires 'DBD::Pg', '3.6.0';
```

Now you can run `carton` installing the extra modules:

```
$ carton install -cpanfile=cpanfile.local
```

All these commands need to be executed in the directory containing the LibreCat installation!