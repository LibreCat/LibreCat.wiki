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
#Communicates with external CAS server.
#Stores information in session key "auth_sso"
auth_sso:
  - path: "/auth/cas"
    class: "auth-sso-cas"
    i18n: "auth_sso.cas.label"
    package: "CAS"
    options:
      cas_url: "https://localhost:8443/cas"
      authorization_path: "/session/sso"
      uri_base: "http://localhost:5001"
      session_key: "auth_sso"

#Uses session key "auth_sso" to create user session
session_sso:
  - path: "/session/sso"
    package: "Simple"
    options:
      uri_base: "http://localhost:5001"
      session_key: "auth_sso"
      denied_path: "/access-denied"
      success_path: "/"
```

At the login screen, a new link will appear below, containing the text "authenticate with CAS".

"Plack::Auth::SSO::CAS" or "CAS" as a short name, is a Plack application that does all the communication with the external CAS server.

These are the possible options:

* **path**: path where the plack application is mounted. This is the internal path. So if your application is behind a proxy server, and contains a prefix, the prefix will be added automatically.
* **package**: Short name for "Plack::Auth::SSO::CAS". That's an implementation for "Plack::Auth::SSO". One can also provide the full package name.
* **options**: configuration arguments from "Plack::Auth::SSO::CAS"
* **i18n**: place in the configuration where localized label for the link can be found.
* **class**: CSS class (or classes) that must be added to the link.

When done the plack application stores this information in session key "auth_sso" ..

```
{
  "package": "Plack::Auth::SSO::CAS"
  "package_id": "Plack::Auth::SSO::CAS",
  "response": {
    "content": "<xml response from cas>",
    "content_type": "text/xml"
  },
  "uid": "njfranck",
  "info": {},
  "extra": {}
}
```

..and redirects to the "authorization path" "/session/sso". That is part of your application,
where you have to link the "uid" from the SSO to a user in your database, and create the user session.

For simplicity we've created a simple Plack application that shows how to link this: "LibreCat::Auth::SSO::Simple", or "Simple" as a short name (see below).

## configure Plack::Auth::SSO::CAS:

Options for all implementations of Plack::Auth::SSO:

* **uri_base**: base url for the application. Default: "http://localhost:5000"
* **session_key**: session key where user information is stored. Default: "auth_sso"
* **error_path**: path where user is redirected when authentication fails. Default: "/"
* **authorization_path**: path where user redirected when authentication succeeds. This path must contain the necessary code to link the "uid" to an existing user, and create the user session.
* **id**: id for the application method. Default: package name. This information is copied to the session key "auth_sso.package_id". This way the authorization controller not only knows what authentication method was used ("auth_sso.package" provides this), but can distinguish between different instances of the same method. e.g. multiple CAS servers.

Options for Plack::Auth::SSO::CAS:

* **cas_url**: base url for the CAS server.

## Options for "LibreCat::Auth::SSO::Simple":

Options for all implementations of "LibreCat::Auth::SSO":

* **uri_base**: base url of the applicaton
* **session_key**: place where the authentication hash is stored. Default: "auth_sso"
* **success_path**: when the user session is created, you are redirected here. Default: "/"
* **denied_path**: when the authentication hash does not exist, you are redirected here. Default: "/access_denied".

This package uses the function..
```
LibreCat->user->find_by_username( "my-uid" );
```
to load the user.

If the cas uid is stored in a different attribute of your user records, then add this in config/catmandu.local.yml:
```
user:
  sources:
    # [ .. ]
    - store: search
      bag: user
      username_attr: cas_uid
```
depending on where the user records are stored.