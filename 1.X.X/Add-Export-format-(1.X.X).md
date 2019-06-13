Every record in LibreCat can be exported in various metadata formats. E.g. a public record at
url:

```
http://localhost:5001/record/2737388
```

can be downloaded as a `YAML` file on the route:

``` 
http://localhost:5001/record/2737388.yaml
```

or as a `JSON` file on the route:

```
http://localhost:5001/record/2737388.json
```

Currently LibreCat supports the following export formats:

* json
* jsonl
* yaml
* bibtex
* ris
* rtf
* aref
* mods
* datacite
* dc
* dc_json
* csl_json

A new format can be added by editing the `config/route.yml` file, or better create a new `config/route.yml` in your local [[Layer | Layers (1.X.X)]] with the new format parameters:

```
_prefix:
  route:

exporter:
  publication:
     MYFORMAT:
       package: EXPORTER
       content_type: MIMETYPE
       label: LABEL
       extension: EXTENSION
       options:
          fix: 
             - FIX1
             - FIX2
          OTHER: 
```

where:

* MYFORMAT : a format extension to be used in record urls http://localhost:5001/record/2737388.MYFORMAT
* EXPORTER : the name of a Catmandu::Exporter modiule
* MIMETYPE : a mime type associated with the format
* EXTENSION : optional an file name extension to use when directly downloading the file (e.g. publication.EXTENSION)
* LABEL : a name for this format that can be used in the web frontend
* options : exporter options as defined by the specific Catmandu::Exporter (including the Catmandu::Fix-es one might want to execute.

All export routes under '/record' use the record as stored in the ElasticSearch engine as record source.


