## Participants

* Uni Göttingen
    * Daniel Beucke
    * Peter Kiraly
    * Arash Samadi
    * Nils Windisch

* Uni Bielefeld
    * Petra Kohorst
    * Vitali Peil

* Universiteit Gent
	* Nicolas Franck
	* Patrick Hochstenbach
	* Nicolas Steenlant


## Introduction

Göttingen: 

* need a running system by the end of the year ; 
 * start with a first upload of "fact science" data in October 2016
 * invite users to check the data by email
 * have data reusable for grant submission deadline in January 2017
* issues: how to stay in sync with CRIS system (no API defined yet)
 * a commercial company is in charge of CRIS plugins

Bielefeld:
* in production on a separate branch
* dev branch does not have features that require conversion fast 
  * interaction with CRIS systems will be the first

## Agenda

* state of current librecat
* demonstration of LibreCat::Worker and command line tools
* demonstration of layered templates
* demonstration of I18N (and support for Gettext, Local::Maketext and CSV)
* introduction into Göttingen CDStar file store (based on CouchDB)
* role of catmandu
* filestores
* solr or elasticsearch
* ...

## Schedule for version 1.0

* local layouts
* I18N
* pluggable architecture
* workflows, e.g. validate fields, follow-up actions
* documentation , documentation, documentation ,documentation


## 4. Nice (must)/(to)  have

* Continuous integration tests
* Documentation how to enter the project (branches, versions)
* Switch Bootstap to other frameworks? https://github.com/twbs/bootstrap-sass
* Thoughts on using Dancer? Or provide a clean backend API
* Scenarios how to deploy the software using , git, puppet etc..
* Upgrade to ElasticSearch 2.0
* Support facets on phase queries . Better URI escaping in the templates needed
* Handle server + handle support
* Allow ORCID , CAS, OAuth authentication
* Push+Pull records to/from ORCID
* Field level locking of metadata for editing
* Access to a specific version of a record on a date (e.g. the 2015-05-03 version of record 12313)
* Finish the Memento plugin for Plack
* Add versioning for the FileStore

# Todo September 1st

* [x] Short example of the 'layers' feature (see [[Layers]])
* [x] Master version
* [ ] Neutral (=unbranded + hardcoded bielefeld leftovers gone)
* [x] Backport productions fixes into dev (and master)
* [x] Documentation: installation guide , schema (what fields are expected) , layer + customization , how to add to development , coding style (see [[Installation]], [[Data-schema]], [[Layers]], [[Configuration]], [[Contributing]])
* [ ] ElasticSearch 2.X
* [ ] next workshop in Bielefeld in September

Communication channel: GitHub issues https://github.com/LibreCat/LibreCat/issues
