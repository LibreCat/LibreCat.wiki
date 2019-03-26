Please follow the steps below to upgrade your **Felix** installation (version 0.X.X) to a **Nora** installation (version 1.X.X).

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

With root privileges stop the ElasticSearch index and remove the complete index:

```
# /etc/init.d/elasticsearch stop
# cd /var/lib/elasticsearch/elasticsearch
# rm -rf nodes
# /etc/init.d/elasticsearch start
```

Since a new database structure is used you need to create a new db

```
$ mysql -u root -p < devel/mysql.sql
```

And then import the data from the **Felix** installation

```
$ cd /opt/librecat-nora
$ bash IMPORT-FELIX
```

Move all your **file_store** directories to the new location. Or, change the `config/files.yml` directory pointing to the files data.

Don't forget to edit the `/etc/init.d/librecat` and `/etc/init.d/librecat-workers` paths to point to the new **Nora** installation and restart the website, workers and crontab scripts (need *root* privileges):

```
# service librecat start
# service librecat-workers start
# service cron start
```