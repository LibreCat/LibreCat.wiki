##Record Types:

* Publications
 * Book
 * Book (Editor)
 * Book Chapter
 * Book Review
 * Conference Abstract
 * Conference (Editor)
 * Conference Paper
 * Dissertation
 * Encyclopedia Article
 * Journal Article
 * Special Issue
 * Newspaper Article
 * Preprint
 * Report 
 * Translation
 * Translation (Section)
 * Working Paper
 * Thesis
 * Research Data
* Project
* Award
* Research Group

##Drag and Drop
Submit a publication by drag and drop into the web browser.

##Copycat
Add new publication using a public identifier:
* DOI
* Pubmed ID
* Arxiv ID

##Google Scholar support
All publication pages contain the required HTML headers meta-tags to allow for a better indexation in Google Scholar. View the HTML source code of a publication page.

##Citation Styles
All publications have citation styles available for:
* AMA
* APA
* Frontiers
* Harvard
* IEEE
* LNCS
* MLA
* BibTeX
* RIS

##Latex
Full MathJax Latex support to add mathematical formulas in abstracts and titles.

##Authentication
The authentication is pluggable to local needs. By default a standalone and LDAP based mechanism is available.

##I18N
The interface is multilingual and support currently German and English out of the box.

##Storage Backend
A pluggable storage backend is available. Examples for a file based, Bagit based and Fedora Commons 3.X based storage are shipped with the code.

##Command line support
With Catmandu and the librecat command line tools data processing and cleaning is possible using UNIX scripts.

##OAI-PMH

An OAI-PMH endpoint is by default installed with the LibreCat installation.

BaseURL: http://your_server/oai

MetadataFormats:
* oai_dc - http://www.openarchives.org/OAI/2.0/oai_dc.xsd
* oai_datacite - http://schema.datacite.org/meta/kernel-2.2/metadata.xsd
* mods - http://www.loc.gov/standards/mods/v3/mods-3-0.xsd
* epicur - http://www.persistent-identifier.de/xepicur/version1.0/xepicur.xsd
* rdf - http://www.openarchives.org/OAI/2.0/rdf.xsd
* xMetaDissPlus - http://files.dnb.de/standards/xmetadissplus/xmetadissplus.xsd

##SRU

BaseURL: http://your_server/sru

Explain: http://your_server/sru?operation=explain&version=1.1&recordPacking=xml

##Open Source
The LibreCat is open source and shipped with the same license as the Perl language: http://dev.perl.org/licenses/