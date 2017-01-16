Audit messages keep track of important user actions on publications stored in LibreCat. The audit mechanism can be
activated in LibreCat by adding `audit_message` [[Hook | Hooks]] to the `hooks.yml` configuration files. This hook
should be added to the `after_fixes`. In the example below the audit messages are added when adding and editing publications:

```(yaml)
  publication-new:
   before_fixes: []
   after_fixes:
      - audit_message

  # Code that runs when editing a new publication
  publication-edit:
   before_fixes: []
   after_fixes: 
      - audit_message
```

To have the generated audit messages stored an `audit` [[Worker | Workers]] should be up and running:

```(bash)
$ bin/librecat worker audit start --workers 2 --supervise
```

The audit messages can be viewed with the `librecat audit` command:

```(bash)
$ bin/librecat audit list
047F96EA-DBFA-11E6-B2C2-A3D4590C0FAE 2017-01-16T14:42:34 2737400                              activated by einstein (1234)
0ED1EBD4-DBFA-11E6-B2C2-A3D4590C0FAE 2017-01-16T14:42:51 2737400                              activated by einstein (1234)
1BD4E534-DBFA-11E6-B2C2-A3D4590C0FAE 2017-01-16T14:43:13 2737398                              activated by einstein (1234)
26FCB428-DBFA-11E6-B2C2-A3D4590C0FAE 2017-01-16T14:43:32 2737387                              activated by einstein (1234)
$ bin/librecat audit get 1BD4E534-DBFA-11E6-B2C2-A3D4590C0FAE
---
_id: 1BD4E534-DBFA-11E6-B2C2-A3D4590C0FAE
action: after_fixes
bag: publication
id: '2737398'
message: activated by einstein (1234)
process: hook(publication-return)
time: '1484577793'
...
```

In the backend web interface the 'Audit' view can be activated by setting the `audit` parameter in the
`catmandu.yml` configuration file:

```(yaml)
audit:1
```