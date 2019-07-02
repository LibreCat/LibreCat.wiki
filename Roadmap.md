# Roadmap

For a previous version of the roadmap see: [[Roadmap-(1.X.X)]]

This is a discussion document on desirable features for the next release of LibreCat:

## Services

- Asynchronous uploads of files
  - These could trigger further archiving steps before the files end up in the repository
- More file level metadata slots
    - file versions, pronom-id, license, online/offline, filestore implementation
- Better JSONSchema integration for whitelisting (only top level properties can be whitelisted not deeper levels)
- OCFL support
- Configurable hierarchical classification of publications
- Configurable workflows

## Coding

- Start adding a reference to the publication as hash to every template and use this as starting point for
a step by step migration of templates