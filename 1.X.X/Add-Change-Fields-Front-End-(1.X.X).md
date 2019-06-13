In the chapter [[Add/Change Fields (1.X.X)]] we showed how to add a new field to a record in the catalogging part of LibreCat. The documentation below demonstrates how to add the `foobar` field to the front end. To follow the steps below, all the actions of the [[Add/Change Fields (1.X.X)]] should be installed and working.

Any local change to the LibreCat application is best managed via the LibreCat [[Layers (1.X.X)]] mechanism. To add a new field to the web front end the template `views/front-end/tab_details.tt` should be edited. To do this, follow the steps below:

    $ cd ${HOME}/LibreCat
    $ mkdir -p my-org/views/frontend
    $ cp views/frontend/tab_details.tt my-org/views/frontend

In the example above we assume that the directory `my-org` contains the layer for this application (see [[Layers (1.X.X)]] for more information how to create a layer configuration).

Next, the file `my-org/views/frontend/tab_details.tt` should be edited to add the HTML needed to display the new `foobar` field. For instance around line 100, after the display of the authors, this HTML fragment could be included:

```(html)
[% IF foobar %]
  <div class="row">
    <div class="col-lg-2 col-md-3 text-muted">[% h.loc("frontdoor.tabs.details.foobar") %]</div>
    <div class="col-lg-10 col-md-9">[% foobar | html %]</div>
  </div>
[% END %]
```

Notice the `h.loc("frontdoor.tabs.details.foobar")` statement which provides a translated English/German/... name for this field. To configure this field the local configuration files `my-org/config/locale.en.yml` and `my-org/config/locale.de.yml` need to include a new configuration for the `foobar` translation:

```(yaml)
frontdoor:
    tabs:
        details:
            foobar: "Foobar"
```

When all these files are created and edited, the web server needs to be restarted to have the changes activated.