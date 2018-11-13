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
    package_id: "cas-ugent"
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
* **package_id**: Differentiates two authentication controllers of the same type (mostly for CAS). Set to same value as **package** by default.
* **options**: arguments for package. Some of these options are common:
  * **session_key**: after authentication, a hash is stored in the session containing data about the user, and how he or she was authenticated. See below for more information. Use this if you want this data to be stored elsewhere in the session. Default value is "auth_sso".
  * uri_base: set to uri_base of LibreCat. Don't use.
  * **authorization_path**: path to the Dancer controller where the external user is linked to an internal user.
  * **error_path**: path to the Dancer controller that shows an error when authentication fails.
* **path**: url path the Plack application needs to be attached to. In case your application is proxied: this is the path as it is known within the application.
* **class**: add these css class names to the login button
* **class_icon**: add these css class name to the login icon
* **i18n**: localization key for the button label

Authentication workflow:

* On the login page, a list of buttons appears, one for every SSO you have defined. The button links to the authentication controller.
* The authentication controller redirects to the SSO
* The user is redirected back from the SSO to authentication controller.
* The authentication controller validates the response from the SSO.
* When invalid the user is redirected to error_path (see above).
* When ok the following information is stored in the session_key "auth_sso":

Example of "auth_sso" for CAS:

```
{
  package => "Plack::Auth::SSO::CAS",
  package_id => "cas-ugent",
  response => {
    content => "[xml from cas login]",
    content_type => "text/xml"
  },
  uid => "njfranck",
  info => {
     email => "nicolas.franck@ugent.be"
  },
  extra => {}
}
```

Example of "auth_sso" for ORCID:

```
{
  package => "Plack::Auth::SSO::ORCID",
  package_id => "Plack::Auth::SSO::ORCID",
  response => {
    content => "[json response from orcid]",
    content_type => "application/json"
  },
  uid => "njfranck",
  info => {
     email => "nicolas.franck@ugent.be",
     name => "Nicolas Franck"
  },
  extra => {}
}
```

* The user is redirect to the **authorization_path**. That is the place where the external is linked to an internal user, and a session is created.

P.S. the naming of the routes ( e.g. "/auth/cas" ) does not imply that you cannot have multiple SSO's of the same type, but you'll have to attach them to a different path.

e.g.

* /auth/cas-ugent
* /auth/cas-bielefeld

# Link external user to an internal user

This happens in what we call the authorization controller. The user is redirected here 
after successfull authentication.

Now we have enough information registered in the session key "auth_sso" to make a decision how about to link the external user to an internal one:

* **package**: type of authentication controller
* **package_id**: id of authentication controller. e.g. differentiate between user logged in with CAS from UGent, or one from Bielefeld.
* **uid** : unique identifier
* **info** : hash containing attributes for the user
* **extra** : hash containing additional attributes for the user

## Create an authorization controller

All authorization controller should derive from the base class LibreCat::Auth::SSO.

Current implementations:

* [Simple](https://github.com/LibreCat/LibreCat/blob/master/lib/LibreCat/Auth/SSO/Simple.pm)
  * calls `user->find_by_username( auth_sso.uid )` to find the user

## Register an authorization controller

Open your Dancer configuration (either config.yml or environments/development.yml):

```
authorization_sso:
  - path: "/authorize/sso"
    package: "Simple"
```

Common options:

* **path**: path where your plack application is attached to
* **package**: package name. You can also specify the full package name ( e.g. "LibreCat::Auth::SSO::Simple" )
* **success_path**:
  * where should the user be redirected to after the session is created.
  * Default value: "/"
* **denied_path**:
  * where should the user be redirected to if authorization fails.
  * Default value: "/access_denied"
* **session_key**: name of session key where the auth_sso is stored

# Notes:

* This implementation does not require one authorization controller for every authentication controller. One authorization controller can differentiate between them using the information from the session key "auth_sso". So you can set the option "authorization_path" to the same value for every authentication controller you define.
* If you change the  **session_key**" in an authentication controller, then make sure to set it to the same value in the authorization controller.