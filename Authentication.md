Authentication in LibreCat is done via a sequence of authentication methods configured by the 'authentication' key found
in the file 'catmandu.local.yml':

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

First, the user credentials are matched against a 'builtin_users' users database which is available when installing LibreCat. This 'builtin_users' usually only contains one administrative user 'einstein'. The configuration for this account can be found in the 'catmandu.local.yml' file.

Second, when a login doesn't match the previous section then 'researcher' database will be queried to find login
credentials. This database can be managed via the administative website 'Admin' > 'Manage Accounts'. When creating
a new user with 'Account Type' set to 'External' it will be added to the researcher database.

Third, when a login doesn't match the previous section then the LDAP database will be queried for credentials. To be
able to use the Librecat web interface **a user should be registered first**! Use the  the administative website 'Admin' > 'Manage Accounts' to register users.