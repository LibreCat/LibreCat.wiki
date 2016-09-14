Authentication in LibreCat is done via a sequence of authentication methods configured by the 'authentication' key found
in the file 'config/catmandu.local.yml' (it is highly **recommended** to use the [[Layers]] feature when creating local settings):

```(yaml)
authentication:
  package: LibreCat::Auth::Multi
  options:
    methods:
      # password auth against users in config
      - package: LibreCat::Auth::Bag
        options:
          store: builtin_users
          username_attr: login
      # password auth against database users
      - package: LibreCat::Auth::Bag
        options:
          store: search
          bag: researcher
          username_attr: login
      # LDAP auth
      - package: LibreCat::Auth::LDAP
        options:
          host: 'ldaps://ldaps.ugent.be'
          base: '********'
          password: '********'
          auth_base: 'ugentID=%s,ou=people,dc=UGent,dc=be'
          search_filter: '(uid=%s)'
          search_base: 'dc=ugent, dc=be'
          search_attr: 'ugentID'
```

The configuration above shows three authentication methods.

First, the user credentials are matched against a 'builtin_users' users database which is available when installing LibreCat. These 'builtin_users' usually only contain one administrative user 'einstein'. The configuration for this account can be found in the 'catmandu.local.yml' file.

Second, when a login doesn't match the previous section then 'researcher' database will be queried to find login
credentials. This database can be managed via the administative website 'Admin' > 'Manage Accounts'. When creating
a new user with 'Account Type' set to 'External' it will be added to the researcher database.

Third, when a login doesn't match the previous section then the LDAP database will be queried for credentials. The
configuration options available for the LDAP authentication mechanism:

* **host** - The URL to the LDAP server. Use ldaps:// for a secure connection. Required
* **auth_base** - The base to use when authenticating user credentials. Required
* **base** - When a double binding is required, the bind parameters before checking user credentials.
* **password** - An optional password required when doing a double binding.
* **search_filter** - Some LDAP servers may require you to lookup a user identifier. Set a search filter to lookup a user. E.g. search_filter => '(uid=%s)'.
* **search_base** - The base to search with a search_filter. E.g. search_base => 'dc=ugent, dc=be'
* **search_attr** - The attribute to return from a search filter. E.g search_attr: 'ugentID'

Other authenticaton methods can be created by creating Perl modules with the 'LibreCat::Auth' role (see lib/LibreCat/Auth.pm).

To be able to use the Librecat web interface with any of the authentication methods above **a user must be registered first in the LibreCat database**! Use the administative website 'Admin' > 'Manage Accounts' to register users.

The authentication procedure can be tested with the 'authentication_admin.pl' command line script:

```(bash)
$ bin/authentication_admin.pl -p einstein
Password:
OK
---
_id: 1234
login: einstein
password: $2a$08$p1zhJInkNqy9nvMFsEPde./hU4ERNQuX2UQUjZA/ddrp1uUXikn/6
super_admin: 1
...
```