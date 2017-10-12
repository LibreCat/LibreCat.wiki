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

Install the **Nora** installation into a **separate directory** from the Felix installation and follow the [[Installation]] instructions. We assume there are now two installations available on your server:

   * `/opt/librecat-felix` - the **Felix** installation
   * `/opt/librecat-nora` - the **Nora** installation

In the **Felix** installation execute the **Nora** `EXPORT-FELIX` script to export all your data:

```
$ cd /opt/librecat-felix
$ bash /opt/librecat-nora/EXPORT-FELIX
```

In the **Nora** installation delete first all *demo* data:

```
$ cd /opt/librecat-nora
$ ./index.sh drop_all
```

And then import the data from the **Felix** installation

```
$ cd /opt/librecat-nora
$ bash IMPORT-FELIX
```
