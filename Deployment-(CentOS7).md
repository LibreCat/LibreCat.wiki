The etc directory of the LibreCat distribution contains some example files how to deploy the application using an Apache frontend.

Install the `librecat.service` in the `/etc/systemd/system` directory:

```
$ cp etc/librecat.service /etc/systemd/system
```

This service description will use `etc/librecat.initd` to start and stop the service. Check the file for local settings.

To install and enable the service use the appropiate `systemctl` commands:

```
# systemctl daemon-reload
# systemctl enable librecat.service
# systemctl start librecat.service
# systemctl status librecat.service
```

Install the `librecat-workers.service` in the `/etc/systemd/system` directory:

```
$ cp etc/librecat-workers.service /etc/systemd/system
```

This service description will use `etc/librecat-workers.initd` to start and stop the service. Check the file for local settings.

To install and enable the service use the appropiate `systemctl` commands:

```
# systemctl daemon-reload
# systemctl enable librecat-workers.service
# systemctl start librecat-workers.service
# systemctl status librecat-workers.service
```

Install the librecat.httpd_conf in the /etc/httpd/conf.d directory:

```
$ cp etc/librecat.httpd_conf /etc/httpd/conf.d/librecat.conf
$ service httpd restart
```

Install the crontab update scripts (check the file for local settings):

```
$ cp etc/librecat.crond /etc/cron.d/librecat
$ service crond restart
```