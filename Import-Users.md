User accounts need to be added to the LibreCat users database in order for them to access the backend catalog.
These accounts can be added via the web admin menu 'Admin -> Manage Accounts -> Add new account' or via the command line.

Three account types are available:

* **Local** : accounts connected to a (local) authentication database such as LDAP
* **External** : accounts for external users for which no service such as LDAP are available
* **Internal** : hard coded user accounts defined in the YAML [[configuration | Configuration]] files

To create a new user account via the web admin menu, login as the superuser 'einstein'. In the `Admin` menu choose
the `Manage Accounts` option and click `Add new account`. Select if you want to add a 'local' or 'external' account. For external accounts the LDAP [[Authentication]] configuration needs to be updated with local settings. Next, a user 'Name' and 'Login' are mandatory fields. Don't forget to flag the 'Active' status if you want the user to be able to login.
