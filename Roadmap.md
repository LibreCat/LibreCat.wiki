# Roadmap

(should be sorted by priority)

## Feature layering
- [ ] abstraction where layout files are stored, how they can override/add-to existing templates
- [ ] abstraction of optional features

## Metadata Store

- [ ] abstraction layer needed?
- [ ] separate storing and indexing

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
