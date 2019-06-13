[[images/architecture.jpg]]

The LibreCat application is a Perl [Dancer](https://metacpan.org/pod/Dancer) application which provides a 
catalog, a search engine and API interfaces such as [OAI-PMH](https://www.openarchives.org/pmh/) and 
[SRU](http://www.loc.gov/standards/sru/). 

All metadata records are stored in backend [[Metadata Stores|Import Data (1.X.X)]]. Two metadata stores are used in LibreCat: 

1. A *backup* store is used to keep a safe copy of all records. This should preferably be a relational database such as MySQL or PostGRES.
2. A *search* store is used to query stored records. In the current version of LibreCat, ElasticSearch is required as search store.

All binary files are store in a backend [[File Store (1.X.X)]]. This file store is an abstraction layer between the LibreCat application and the actual storage of content on disk. In the current version of LibreCat three different file store implementations are available:

* *LibreCat::FileStore::Simple* - a simple (fast) disk based storage.
* *LibreCat::FileStore::BagIt* - all binary files for a publication are stored in the [BagIt](https://en.wikipedia.org/wiki/BagIt) format.
* *LibreCat::FileStore::FedoraCommons* - all binary files for a publication are stored in a [FedoraCommons 3.X](http://fedorarepository.org/) database.

If a [[CSL-Server | CSL Server (1.X.X)]] installed, then it will be used to calculate citation styles for records stored in LibreCat.

A [Gearman Job Server](http://gearman.org/) is available for load balancing some computing intensive tasks (see also [[Workers]]). 

The complete management of the LibreCat collections (upload, change, edit, delete)  can be 
handled via the HTML frontend as well as using a suite of command line tools.

Authentication mechanism are pluggable using the [[LibreCat::Auth | Authentication (1.X.X)]] module. In the current implementation two authentication methods are available:

* *LibreCat::Auth::Bag* - which uses one of the Metadata Stores
* *LibreCat::Auth::LDAP* - which uses an LDAP backend

Authentication modules can be chained so that if one authentication method fails an other one can be tried.