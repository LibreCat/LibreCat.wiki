## Layers

- web frontend

    - HTTP
    - SRU
    - OAI
    - JSON
    - RIS, BIBTEX

- backend `dancer` application

- main database (any `catmandu::store`)

    - Bielefeld: mysql
    - Gent: postgresql

- filestore (any `catmandu::store`)

    - Bielefeld: simple filesystem, path based on the record key
    - Gent: additional fedora & bagit for preservation

- filestore with thumbnails only

- elasticsearch for indexing

- workers with gearman, e.g. to update index

- command line tool `bin/librecat`, that will use the dancer app logic to list, store, export data


## At any time there will be at least 5 processes running:

- apache or nginx
- dancer app
- main store
- search service
- gearman

For each kind of worker, there will be a deamon running in the back, e.g. logging, thumbnail creation, sending emails...


## External open source tools included:

- For citation formating in styles, we use a CSL server ; needs refactoring to play with the new architecture with a worker.

- For mathematic formulas there is mathjax included to include math via latex.

