Workers require a running [Gearman](http://gearman.org/) job server.

## Starting and stopping a worker

Starting and stopping a worker is done through the `librecat worker` command.

    # Start and stop 1 mailer worker daemon
    carton exec bin/librecat worker mailer start
    carton exec bin/librecat worker mailer stop

    # Start and stop 3 indexer worker daemons and 1 supervisor process.
    # The supervisor will try to restart crashed worker processes.
    carton exec bin/librecat worker indexer start --workers 3 --supervise
    carton exec bin/librecat worker indexer stop --workers 3 --supervise

## Adding jobs

    # Index all publications
    carton exec perl bin/librecat index --bag publication
    # Index a single publication
    carton exec perl bin/librecat index --bag publication --id 1234

## Inspecting job queue status

    carton exec bin/librecat queue
