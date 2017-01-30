User accounts need to be added to the LibreCat users database in order for them to access the backend catalog.
These accounts can be added via the web admin menu or via the command line.

Three account types are available in LibreCat:

* **Local** : accounts connected to a (local) authentication database such as LDAP
* **External** : accounts for external users for which no LDAP services are available
* **Internal** : hard coded user accounts defined in the YAML [[configuration | Configuration]] files

### Web admin

To create a new user account via the web admin menu, login as the superuser 'einstein'. In the `Admin` menu choose
the `Manage Accounts` option and click `Add new account`. Select if you want to add a 'local' or 'external' account. For external accounts the LDAP [[Authentication]] configuration needs to be updated with local settings. Next, a user 'Name' and 'Login' are mandatory fields. Don't forget to flag the 'Active' status if you want the users to be able to login.

### Command line

To import users from the command line, you need to an YAML file with details of one or more users. An example of such a YAML
file is shown below.

Example import file for a 'local' account:

```(yaml)
---
account_status: active
account_type: local
edit_mode: normal
first_name: James
last_name: Brown
full_name: James, Brown
login: jbrown
style: apa
...
```

Example import file for an 'external' account:

```(yaml)
---
account_status: active
account_type: local
edit_mode: normal
first_name: James
last_name: Brown
full_name: James, Brown
login: jbrown
password: $2a$08$behhk5KJFdOEikseyfFZsOdx64I7qfcQOcLmvue9OGdWER7Apk8v.
style: apa
...
```

At least following fields need to be provided (see [[Data schema]] for a complete list):

* **account_status** : `active` | `inactive`
* **account_type** : `local` | `external`
* **edit_mode** : `normal` | `expert`
* **first_name** : First name of the user
* **last_name** : Last name of the user
* **full_name** : Full name of the user (syntax: last_name, first_name)
* **login** : the (LDAP) login name of this user
* **password** : the bcrypt encoded password of the user (use the command line tool bmkpasswd to generate them) [only for external users]
* **style**: the preferred citation style for this user (if available)

A YAML file with one or more of the user records above can be imported into the LibreCat user database with the command:

```(bash)
$ bin/librecat user add /tmp/users.yml
```

When no `_id` field is present in the YAML file it will be generated and a new user record will be added. When a '_id'
field is present, then the existing records with that id will be overwritten.

### Configuration file

When installing LibreCat a hard coded superuser account `einstein` is available. The configuration for this account is 
available in the `config/catmandu.local.yml` file. To add or change hardcoded users the `store` configuration for `builtin_users` needs to be edited:

```(yaml)
store:
  builtin_users:
    package: Hash
    options:
      init_data:
        # stored password authentication
        - _id: 1234
          login: einstein
          password: '$2a$08$p1zhJInkNqy9nvMFsEPde./hU4ERNQuX2UQUjZA/ddrp1uUXikn/6'
          super_admin: 1
          account_status: active
```

It is very much advised to delete this account and create your own `super_admin` (Library Admin) account via the LibreCat web admin menu.

### Initial import & updates

To keep the LibreCat author database up to date, at regular intervals user accounts from the LDAP database need to be imported. The `librecat convert` command can be used to retrieve a YAML dump of all user accounts in your organisation. E.g

```(bash)
$ bin/librecat convert LDAP \
           --host "ldaps://ldaps.ugent.be:636" 
           --search_base "ou=people,dc=ugent,dc=be"
           --search_filter "(objectclass=ugentEmployee)"
           to YAML > /tmp/users.yml
```

Contact your local IT department to get the correct parameters and authorization for downloading a complete user database. The `user.yml` file contains too much data and doesn't have the correct fields to be imported into the LibreCat database. 
Also, to update the user database, new users should be added and existing users need to be updated. For this you need to merge the existing data with the processed LDAP records. Use the 'bin/librecat user export' command to get a YAML file of all users registered in the LibreCat database:

```(bash)
$ bin/librecat user export > /tmp/all_users.yml
```

Use tools such as Catmandu , Python or Perl to transform the LDAP output in the YAML format used in the author record examples above and the merge the new records with the old `all_users.yml` database. An updated YAML file can be imported again with the `bin/librecat user add` command:

```(bash)
$ bin/librecat user add /tmp/all_users.yml
```

