Please follow the steps below to upgrade your **Nora** installation (version 1.X.X) to a **Oscar** installation (version 2.X.X).

Stop the LibreCat web frontend and workers (need *root* privileges):

```
# /etc/init.d/librecat stop
# /etc/init.d/librecat-workers stop
```

Stop all cron scripts (need *root* privileges):

```
# /etc/init.d/crond stop
```

Install the **Oscar** installation into a **separate directory** from the Nora installation and follow the [[Installation]] instructions. We assume there are now two installations available on your server:

   * `/opt/librecat-nora` - the **Nora** installation
   * `/opt/librecat-oscar` - the **Oscar** installation
