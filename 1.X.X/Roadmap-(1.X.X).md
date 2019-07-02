# Roadmap

(should be sorted by priority)

## Version
- [ ] new major release - Nora
- [ ] more frequently patch release

## Documentation
- [ ] how to add icons (svg way)
- [ ] cookbook
  - [ ] How to use `xargs`with LibreCat
- [ ] editorial manual (for admin and user)
- [ ] automatically inline documentation from Perl scripts
- [ ] how to lint Sass in Atom
- [ ] example snippets for fields (checkbox, ...)
- [ ] generation of IDs
- [ ] Perl ENV (might be part of the cookbook)
- [ ] Validation using JSON Schema
- [ ] Validation in the frontend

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
- [x] clone a record
- [ ] improvements on accessibility
- [ ] improvements on usability
- [ ] improvements on the multi language handling
- [ ] using more gearman for heavy computing tasks like indexing or file handling
- [ ] move record validation from browser to server
- [ ] memento integration
- [ ] check if ´gearman´ is needed for a development environment (use Minion?)
- [ ] validation tool for a layer (are all (file) references satisfied, is each referenced field defined in the schema, etc.)
- [ ] implement the Memento protocol 
- [ ] implement LDF protocol

## Infrastructure
- [ ] use ´gearman´more to decouple indexing etc. from the frontend processes

## Blocker
- [ ] make sure that tinkering with hidden `<input>`'s in the forms don't harm your data

## Other
- [ ] check if ´bin/authentication_admin.pl´ uses the layer or just integrate the functionality in ´bin/librecat´
- [ ] LibreCat-CLI as separate project