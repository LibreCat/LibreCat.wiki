# Organisational Details

## Date

Monday  November 12 , 13:00  - 17:00
Tuesday November 13 ,  09:00 - 15:30

## Location

Ghent University Library, Main Building, Sint-Hubertusstraat 8, 9000 Ghent
[see it on Google Maps](https://www.google.com/maps/place/Sint-Hubertusstraat+8,+9000+Gent/@51.0445062,3.722251,17z/data=!3m1!4b1!4m5!3m4!1s0x47c3715af37d0a71:0xc4802ad0c5c32704!8m2!3d51.0445062!4d3.724445)

## Social Event

19:00

Brasserie HA’

http://www.brasserieha.be/

Kouter 29, BE 9000 Gent

# Participants

* Johann Rolschewski ([slides](http://jorol.de/2018-Catmandu-Workshop/#1))
* Carsten Klee
* Petra Kohorst
* Vitali Peil
* Friedrich Summann
* Nicolas Franck
* Nicolas Steenlant
* Patrick Hochstenbach
* Dries Moreels
* Snorri Briem
* Maria Hedberg
* Matthias Vandermaesen

# Preliminary topics for the meeting

* State of the projects
* LibreCat/Catmandu Search engine alternatives (like BlackLight, VuFind, but more basic)
   * https://www.lukida.org/ (GBV)
   * http://gbv.github.io/daia/daia.html
   * http://gbv.github.io/paia/paia.html
* FIG : Fix Interest Group
* Catmandu Paths
* Vlaamse kunstcollectie
   * https://arthub.vlaamsekunstcollectie.be/nl
   * https://github.com/VlaamseKunstcollectie/Arthub-Frontend
   * https://github.com/thedatahub/datahub
   * https://github.com/thedatahub/Datahub-Factory
   * https://github.com/thedatahub/Datahub-Factory-Pipelines
   * https://github.com/thedatahub/Datahub-Factory-Arthub
* BackPAN
   * List of modules: https://gist.github.com/vpeil/7b0e64d2a9257cc21c41bed0efe196bf
* Documentation
   * Johann will set up a [MkDocs](https://www.mkdocs.org/) installation for the documentaion of Catmandu (see http://catmandu.jorol.de/ for example)
   * See https://metacpan.org/about/missing_modules for best practice of documentation modules
   * Carsten will provide examples of MARCspec for the Catmandu [cheat sheet](http://librecat.org/assets/catmandu_cheat_sheet.pdf) 
* LibreCat Validation/FormHandler
* Best Practice for Perl dependencies
   * In new MkDocs pages we will start with a best practices page
   * Get list of Catmandu dependencies [here](http://jorol.de/2018-Catmandu-Workshop/tools/dependencies.xlsx)
* Testing framework against many relevant Catmandu modules
   * use App::cpm for parallel installation of dependencies
* Master journal list (for autocomplete etc)
   * https://data.dnb.de/opendata/
   * https://lobid.org/resources/api ( has the data of ZDB  )
   * https://gokb.org/
* Shorten command line statements
   * https://fishshell.com/
* ElasticSearch configuration
* Roadmap
   * [C] Pipelining, reduce, state records
   * [L,C] API + Minion
   * [L] Research Data
       * Schema.org
       * Large file support
       * ZIP
       * Nginx streaming
       * Arbitrary metadata to files
   * [L] Form/validation
   * [L] Transactional safety
   * [C] Catmandu::Importer::Folio
   * [L] Mass editing
   * [C] Natural Language Analysis
   * [L] Interface to make results of dedup analysis happen
   * [L] ORCID login
   * [L] Autocreate users
   * [C] Fulltext search
   * [C] Metadata extraction from PDF
   * [L] Fancy statistics
   * [L] Integration with Zenodo, Figshare