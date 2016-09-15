In the chapter [[Add/Change Fields]] we showed how to add a new field to a record in the catalogging part of LibreCat. The documentation below demonstrates how to add the `foobar` field to the front end. To follow the steps below, all the actions of the [[Add/Change Fields]] should be installed and working.

Any local change to the LibreCat application is best managed via the LibreCat [[Layers]] mechanism. To add a new field to the web front end the template `views/front-end/tab_details.tt` should be edited. To do this, follow the steps below:

    $ cd ${HOME}/LibreCat
    $ mkdir -p my-org/views/frontend
    $ cp views/frontend/tab_details.tt my-org/views/frontend

Now the file `my-org/views/frontend/tab_details.tt` should be edited to add the HTML to display the new `foobar` field. For instance around line 100, after the display of the authors, this HTML fragment can be included:

```(html)
[% IF foobar %]
  <div class="row">
    <div class="col-lg-2 col-md-3 text-muted">[% h.loc("frontdoor.tabs.details.foobar") %]</div>
    <div class="col-lg-10 col-md-9">[% foobar | html %]</div>
  </div>
[% END %]
```

Notice the `h.loc("frontdoor.tabs.details.foobar")` statement which provided a I18N locale message for this field. To configure this field the locale configuration files `my-org/config/locale.en.yml` and `my-org/config/locale.de.yml` need to include a new configuration for the `foobar` translation:

```(yaml)
frontdoor:
    tabs:
        details:
            foobar: "Foobar"
```

When all these files are created and edited, the web server needs to be restarted to have the changes activated.