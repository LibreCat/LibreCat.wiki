Please follow the steps below to upgrade you **Felix** installation to a **Nora** installation.

Stop the LibreCat web frontend and workers (need *root* privileges):

```
# /etc/init.d/librecat stop
# /etc/init.d/librecat-workers stop
```

Stop all cron scripts (need *root* privileges):

```
# /etc/init.d/crond stop
```

Export all the *user*, *publication*, *department*, *project* and *research_group* data:

```
$ cd ${LIBRECATHOME}
$ ./index.sh export
```

Install the **Nora** installation into a separate directory and follow the [[Installation]] instructions