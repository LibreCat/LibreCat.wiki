# Roadmap

(should be sorted by priority)

## Version
- [ ] new major release - Nora
- [ ] more frequently patch release

## Documentation
- [ ] how to add icons (svg way)
- [ ] cookbook
- [ ] editorial manual (for admin and user)
- [ ] automatically inline documentation from Perl scripts
- [ ] how to lint Sass in Atom
- [ ] example snippets for fields (checkbox, ...)

## Linting
- [ ] linting (JS, CSS, HTML, tt, Perl)
  - [ ] integrate Code Climate

## Tests
- [ ] testing (Perl, JS)
- [ ] testing GUI (Selenium?)

## Nice-to-have
- [ ] roles 
- [ ] refactoring storage metadata
- [ ] ORCID integration
- [ ] clone a record
- [ ] improvements on accessibility
- [ ] improvements on usability
- [ ] improvements on the multi language handling










# OLD Delete

## Feature layering
- [x] abstraction where layout files are stored, how they can override/add-to existing templates
- [ ] abstraction of optional features

## Metadata Store

- [ ] abstraction layer needed?
- [x] separate storing and indexing

## FileStore

- [x] abstraction layer
- [x] filestores
  - [x] Simple
  - [x] BagIt
  - [x] FedoraCommons 
- [ ] interaction with GUI

## Job server & job queue

- [x] using Gearman
- [x] jobs
  - [x] uploader
  - [x] image resizer
  - [x] indexer
  - [ ] logger
  - [x] mailer
