Workers require a running [Gearman](http://gearman.org/) job server.

## Starting and stopping a worker

Starting and stopping a worker is done through the `librecat worker` command.

Start and stop 1 mailer worker daemon:

    $ bin/librecat worker mailer start
    $ bin/librecat worker mailer stop

Start and stop 3 indexer worker daemons and 1 supervisor process.
The supervisor will try to restart crashed worker processes.

    $ bin/librecat worker indexer start --workers 3 --supervise
    $ bin/librecat worker indexer stop --workers 3 --supervise

## Adding jobs

Index all publications:

    $ bin/librecat index --bag publication

Index a single publication:

    $ bin/librecat index --bag publication --id 1234

## Inspecting job queue status

    $ bin/librecat queue
