Contrary to the normal way of signing in, i.e. using a web form with a username and password, using an Single Sign On authentication (SSO) system requires some additional work:

* Define a route that redirects to the SSO
* Define a route that validates the SSO authentication when the user is redirected back from the SSO
* Link the external user record to a record in the application database

The first two parts can be done in one route also, and that is the way 
it is implemented here.

# Configure external authentication

Open your Dancer configuration file (config.yml or environmnents/development.yml):

```
auth_sso:
  - path: "/auth/cas"
    class: "auth-sso-cas btn btn-not-strict btn-default btn-block"
    i18n: "auth_sso.cas.label"
    class_icon: "fa fa-sign-in"
    package: "CAS"
    options:
      cas_url: "https://localhost:8443/cas"
      authorization_path: "/authorize/sso"
```

What is done:

* An object of class Plack::Auth::SSO::CAS is created with options "cas_url" and "authorization_path"
* This object has a method "to_app" that returns a raw Plack application
* This Plack application is attached to the route "/auth/cas"

There are other implementations available:

* [ORCID](https://metacpan.org/pod/Plack::Auth::SSO::ORCID)
* [Shibboleth](https://metacpan.org/pod/Plack::Auth::SSO::Shibboleth)

All options:

* **package**: implementation of Plack::Auth::SSO. Can be specified as as the full package name (e.g. "Plack::Auth::SSO::ORCID" instead of just "ORCID")
* **options**: arguments for package. Mostly implementation specific.
* **path**: url path the Plack application needs to be attached to. In case your application is proxied: this is the path as it is known within the application.
* **class**: add these css class names to the login button
* **class_icon**: add these css class name to the login icon
* **i18n**: localization key for the button label

# Link external user to an internal user