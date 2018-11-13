Contrary to the normal way of signing in, i.e. using a web form with a username and password, using an Single Sign On authentication (SSO) system requires some additional work:

* Define a route that redirects to the SSO
* Define a route that validates the SSO authentication when the user is redirected back from the SSO
* Link the external user record to a record in the application database

The first two parts can be done in one route also, and that is the way 
it is implemented here.

# Configure external authentication

 

# Link external user to an internal user