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

The audit messages can be views with the `librecat audit` command:

```(bash)
$ bin/librecat audit list
B2797B06-D288-11E6-86E0-BBC98EB987BC 2017-01-04T14:18:43Z 2737385  publishing a book_editor by 1234
B46B601E-D288-11E6-86E0-BBC98EB987BC 2017-01-04T14:18:46Z 2737383  publishing a journal_article by 1234
E049E97A-D289-11E6-86E0-BBC98EB987BC 2017-01-04T14:27:09Z 2737383  returning a journal_article by 1234
E3957824-D289-11E6-86E0-BBC98EB987BC 2017-01-04T14:27:15Z 2737385  returning a book_editor by 1234
E6260400-D284-11E6-86E0-BBC98EB987BC 2017-01-04T13:51:32Z <new>    creating a new report by 1234
EA2EE94A-D284-11E6-86E0-BBC98EB987BC 2017-01-04T13:51:38Z <new>    creating a new research_data by 1234
$ bin/librecat audit get E049E97A-D289-11E6-86E0-BBC98EB987BC
---
_id: E049E97A-D289-11E6-86E0-BBC98EB987BC
action: get /return/2737383
bag: publication
date_created: 2017-01-04T14:27:09Z
date_updated: 2017-01-04T14:27:09Z
id: '2737383'
message: returning a journal_article by 1234
process: LibreCat::App::Catalogue::Route::publication
time: 1483540029
...
```