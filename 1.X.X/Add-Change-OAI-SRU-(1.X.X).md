In the previous sections [[Add/Change Fields (1.X.X)]] and [[Add/Change Fields Front-End (1.X.X)]] demonstrated how fields can be 
added or changed in the backend or front-end of the LibreCat. In this sections some hints will be provided to add new 
fields to the OAI and SRU backends and change other configuration settings for these services.

The OAI and SRU API-s are configured using the Dancer configuration file `config.yml` in the main LibreCat installation
directory. This `config.yml` file can't be easily overwritten as demonstrated in the previous sections for the Catmandu configuration files in the `config/` directory. To change any Dancer configuration settings, the complete `config.yml` needs to be edited with new values.

For the demonstration below it is assumed that all [[Layers (1.X.X)]] configuration steps have been done and a local layer directory is available at `/opt/librecat-myorg`.

To overwrite the Dancer configuration setting, copy the `config.yml` file from the main installation directory to the local layers directory:

```(bash)
$ cd ${HOME}/LibreCat
$ cp config.yml /opt/librecat-myorg
$ cd /opt/librecat-myorg
```

Now edit the Dancer configuration file with local setting. For instance, at line 63 the name of the OAI-PMH repository can be set:

```(yaml)
     repositoryName: 'PUB - Publications at Bielefeld University'
```

Change it into your own institution name:

```(yaml)
     repositoryName: 'Open Papers - Open Access at MyOrg!'
```

To set these new settings, the Dancer application needs to be started with the `DANCER_CONFDIR` environmental parameter set to the local layers directory:

```(bash)
$ cd ${HOME}/LibreCat
$ DANCER_CONFDIR=/opt/librecat-myorg ./boot.sh
```

When the system starts go to the OAI-PMH URL http://localhost:5001/oai?verb=Identify to view the new repositoryName setting in place:

```(bash)
$ curl "http://localhost:5001/oai?verb=Identify"
```

To change the way how publication fields are mapped into OAI-DC, MODS or other formats, check the `metadata_formats` parameter in the Dancer `config.yml` file. For instance the MODS configuration looks like:

```(yaml)
        metadataPrefix: mods
        schema: "http://www.loc.gov/standards/mods/v3/mods-3-0.xsd"
        metadataNamespace: "http://www.loc.gov/mods/v3"
        template: views/export/mods.tt
        cql: 'status exact public'
        fix: ["fixes/to_mods.fix"]
```

To add an extra field to the MODS export file a local `views/export/mods.tt` template needs to be created:

```(bash)
$ cd /opt/librecat-myorg 
$ mkdir -p views/export
$ cp ${HOME}/LibreCat/views/export/mods.tt views/export
```

By editing the local copy of the MODS export file the MODS structure can be changed.

When a local Dancer configuration file is used, then it must also be set in the global start up script. An example of such as script can be found in the 'etc' directory:

    $ ls -ld etc/librecat.initd

See [[Deployment CentOS7 (1.X.X)]] for more information.