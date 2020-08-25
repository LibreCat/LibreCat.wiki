Authentication in LibreCat is a proces in two parts:

1) The user login should exist in the local database. 
2) The user password should match one of the configured authentication mechanisms.

To get authentication working a first task is to create user records via the *admin* interface in the web forms, our uploading
user records via the command line. 

For instance, to upload one or more user records via the command line a YAML input file can be used:

```
$ cat /tmp/users.yml
---
account_status: active
first_name: John F.
full_name: Kennedy, John F.
last_name: Kennedy
login: john
---
account_status: active
first_name: Natalie
full_name: Portman, Natalie
last_name: Portman
login: natalie
...
$ bin/librecat user add /tmp/users.yml
```

When users exist they can have a password authentication via multiple mechanism. By default the LibreCat configuration gives
an example how a password can be checked via the configuration file, the internal user database, or an LDAP query. But, also
Single-Signon methods can be used (see: SSO).

Check the 'authentication' key found in the file 'config/catmandu.local.yml' (it is highly **recommended** to use the [[Layers]] feature when creating local settings):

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
For testing purposes you can also pass the parameters on the command line, for a test against a directory sever this would be:
```(bash)
$ bin/authentication_admin.pl --package=LibreCat::Auth::LDAP --param host=ldaps://ldaps.ugent.be --param password='********'  --param search_filter='(uid=%s)' --param search_base='dc=ugent, dc=be' --param search_attr=dn --param base='********' --param auth_base=ugentID=%s,ou=people,dc=UGent,dc=be -p einstein
```

# SSO

LibreCat has basic support for Single-Signon authentication. The local user database still needs to be created, but the password will be checked
by an external website.

To activate the SSO feature edit the `config.yml` file (it is highly **recommended** to use the [[Layers]] feature when creating local settings).
Add a section `auth_sso` and `session_sso` which looks like:

```
# SSO Login
auth_sso:
  - path: '/librecat/auth/cas'
    class: auth-sso-link-cas
    i18n: login_with_cas
    package: CAS
    options:
      cas_url: "https://login.ugent.be"
      authorization_path: '/librecat/auth/authorize'

session_sso:
  - path: '/librecat/auth/authorize'
    package: Simple
    options:
      success_path: '/librecat'
```

The `cas_url` should be set to your local CAS application. Also probably one needs to register the local server at the CAS registry (this depends 
how your local computing department allows services to use CAS authentication). When these settings are active, and the LibreCat is rebooted
a new link will be added to the librecat login page to authenticate via CAS.
