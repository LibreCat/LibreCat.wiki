The etc directory of the LibreCat distribution contains some example files how to deploy the application using an Apache frontend.

Install the librecat.initd in the /etc/init.d directory (check the file for local settings):

```bash
$ cp etc/librecat.initd /etc/init.d/librecat
$ chkconfig -add librecat
$ service librecat start
```

Install the librecat-workers.initd in the /etc/init.d directory (check the file for local settings):

```bash
$ cp etc/librecat-workers.initd /etc/init.d/librecat-workers
$ chkconfig -add librecat-workers
$ service librecat-workers start
```

Install the librecat.httpd_conf in the /etc/httpd/conf.d directory:

```bash
$ cp etc/librecat.httpd_conf /etc/httpd/conf.d/librecat.conf
$ service httpd restart
```

Install the crontab update scripts (check the file for local settings):

```(bash)
$ cp etc/librecat.crond /etc/cron.d/librecat
$ service crond restart
```
