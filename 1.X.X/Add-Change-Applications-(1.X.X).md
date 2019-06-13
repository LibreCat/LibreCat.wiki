The LibreCat application itself can be extended or changed by adding Perl packages to the `lib` directory which contain new functionality. Like when changing fields or the API-s, it is very strongly advised to use the LibreCat [[Layers (1.X.X)]] mechanism to add new functionality. 

For the demonstration below it is assumed that all [[Layers (1.X.X)]] configuration steps have been done and a local layer directory is available at `/opt/librecat-myorg`. 

In this example we will change the LibreCat installation to allow for a head-less install. This is an installation of the LibreCat application only containting the cataloging part but not the search engine front end. To do this, the route to the start page `http://localhost:5001/` needs to be redirected to the cataloging page `http://localhost:5001/librecat`.

Go to the layers directory and create a new route handler for the homepage of LibreCat:

```(bash)
$ cd /opt/librecat-myorg
$ mkdir -p lib/LibreCat/App/Search/Route/
```

In the new `lib/LibreCat/App/Search/Route/` create a new file `home.pm` which contains:

```(perl)
package LibreCat::App::Search::Route::home;

use Dancer qw(:syntax);

get qr{/en/*} => sub {
    session lang => "en";
    redirect '/librecat';
};

get '/' => sub {
    redirect '/librecat';
};

1;
```

When restarting the LibreCat webserver, the new homepage will be redirected to the login screen where the users needs to fill in their credentials and enter the catalogging part.

Using the same techniques, other routes can be added to the application by adding Perl modules in the Route directories of the cataloging or search engine part.

For changing the way how publications are handled , or adding more functionality around publication processing use [[Hooks (1.X.X)]].