# Organisational Details

## Date

Wednesday January 22 2020 , 13:00  - 18:00

Thursday January 23 2020 ,  09:00 - 15:00

## Location

Room L3-108 in the main building of the university
Universitätsstr. 25
33615 Bielefeld

## Social Event

Wednesday January 22, 19:00

Location: [Kuyu](https://www.restaurant-kuyu.de/)

# Participants

- Snorri Briem
- Kevin Carnes
- Nicolas Steenlant
- Nicolas Franck
- Patrick Hochstenbach
- Petra Kohorst
- Vitali Peil
- Jochen Schirrwagen
- Friedrich Summann

# Preliminary topics for the meeting

### General
- Roadmap for the LibreCat software
- Discussion of unsolved issues
- Hands-on-Programming
- Protocols for next generation repositories


### UGent
- Dancer out, and Mojolicious in?
- File Server abstraction into a seperate Mojolicious process
- Gearman out, Minion on
- MySQL support out and default PostgreSQL
- SWORD/JSON support?
- introduce new routes for (new) forms
 
### UBielefeld
- CRIS integration; LibreCat architecture?
- Integration with publication router DeepGreen
- Full ORCID-Sync
- Support different contributor roles

### Agenda for Thursday

- document code chunks to improve w.r.t file handling: [[Code chunks for files]]
- polish existing PRs and probably merge them
- [[Todo list 2020]]
- Start documention version 3.x (Pebbles)

# Results + Agreements

- Further new developments will be made using Mojolicious code. We keep the current backend function like it is.
- We work on separating the front-end from the back-end into a separate project.
- Version 3 (Pebbles) we be launched in Q2 with:
    - PostGres as default
    - Minion instead of Gearman
    - Mojolious in place for future development
- Roles and usersids should be encoded in the token (example will be made available)
- Generic/reusable ORCID code will be moved to WWW::ORCID
    - Any code that requires payed subscriptions will be moved to a layer or new project
- File upload and permanent file storage needs to be rewritten
- OpenAIRE4 defaults need to be more general
- Put author roles with CASRAI vocabulary in the main code
- Transform all editors, translators, etc into the correct CASRAI enhanced author(role)