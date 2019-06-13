Extra Perl packages can be added to a Librecat installation with help of a [[Layer | Layers (1.X.X)]]. In the examples below
we assume a `/opt/librecat-myorg` layer directory was created and configured in `layers.yml`.

To add new Perl packages to the installation, create in the layers directory a `cpanfile` with a listing of
all required packages and minimal version. E.g.

```(bash)
$ cd /opt/librecat-myorg
$ cat cpanfile
requires 'Catmandu::XSD',0;
requires 'Catmandu::AlephX',0;
requires 'Catmandu::MARC',0;
requires 'Catmandu::DBI','>=0.06';
requires 'Catmandu::FedoraCommons','0.4';
requires 'Catmandu::BagIt','>=0.22';
requires 'Linux::Inotify2',0;
```

To install these packages we need to be in the installation directory of LibreCat:

```(bash)
$ cd ${HOME}/LibreCat
$ carton install --cpanfile=/opt/librecat-myorg/cpanfile --path=local
```
