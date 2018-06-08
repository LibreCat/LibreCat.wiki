# Introduction to Single Sign On authentication

Single Sign On (SSO) is a different way of authenticating your users that follows this pattern:

* user visits your website
* no session exists for the user: user is redirected to an external website for authentication (Google, Facebook, CAS ..)
* at the external website, the user fills in his username and password
* the external website redirects back to librecat, providing it some kind of "token".
* librecat exchanges the token for user information.
* librecat loads the user data from its own database (or automatically creates the user when not found), and loads the session

The main differences with classic authentication are:

* sensible information like passwords are stored OUTSIDE
* your application does not need to reinvent the wheel by providing a login form.

# Add support for CAS

Open environments/production.yml:
```
auth_sso:
  - path: "/auth/cas"
    class: "auth-sso-cas"
    i18n: "auth_sso.cas.label"
    package: "CAS"
    options:
      cas_url: "https://localhost:8443/cas"
```

"Plack::Auth::SSO::CAS" or "CAS" as a short name, is a Plack application that does all the communication with the external CAS server.

At the login screen, a new link will appear below containing the text "authenticate with CAS".

Options:

* **path**: path where the plack application is mounted. This is the internal path. So if your application is behind a proxy server, and contains a prefix, the prefix will be added automatically.
* **package**: Short name for "Plack::Auth::SSO::CAS". That's an implementation for "Plack::Auth::SSO". One can also provide the full package name.
* **options**: configuration arguments from "Plack::Auth::SSO::CAS"
* **i18n**: place in the configuration where localized label for the link can be found.
* **class**: CSS class (or classes) that must be added to the link.




