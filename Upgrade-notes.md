Upgrading between patch version numbers (3.5.6 to 3.5.9) should usually be possible directly and not require any intermediate steps.

Upgrades between minor and major version numbers (3.5.6 to 3.6.7) does usually require some manual intervention. It is not recommended to upgrade more than minor version number at a time (from 3.5.6 to 3.7.2). Upgrade instead to the following minor version and run all the migrations and upgrade all documents at `/admin/document/document/maintenance/` before going on to the next minor version number (first 3.5.6 to 3.6.7, then 3.6.7 to 3.7.2).

In some cases further adjustments are needed. If you are running Fidus Writer with custom plugins this will nearly always be the case. See the below notes for specific upgrades for both cases.

**3.11 to 4.0**

* There is a new plugin called "fiduswriter-pandoc". After installing it, you can use it to convert your documents to other
formats. The plugin is not enabled by default.

To enable it, running in the browser, add `'pandoc'` to the `INSTALLED_APPS` setting in your `configuration.py` file.

Alternaitvely, if you instead want to connect with a pandoc server, add `'pandoc_on_server'` to `INSTALLED_APPS` and add
the following to your `configuration.py` file:

    PANDOC_SERVER = 'http://your-pandoc-server:port'

* The settings `WS_PORTS` and `PORT` have been replaced by `PORTS`. The `runserver` management command will run on all the ports
specified in `PORTS`. If you have a custom setup, you will need to adjust your `configuration.py` file. Note that if you have
more than one port specified in `PORTS`, the websocket connection used in any particular document will be deterministically
chosen based on the document id. This means that if you have a setup with multiple threads running behind a load balancer,
you will need to adjust your settings. See also [[Using a load balancer]].

**3.10 to 3.11**

* In JavaScript, the syntax for loading CSS files has changed. Instead of `ensureCSS(['filename1.css', 'filename2.css', ...])` or `ensureCSS('filename.css')`, use instead: `ensureCSS([staticUrl('css/filename1.css'), staticUrl('css/filename2.css), ...])` or `ensureCSS(staticUrl('css/filename.css'))`.

* `proxy_views.py`: This file is deprecated (will be removed in a future version). Use asynchronous Django views instead.

**3.6 to 3.7**

* Fidus Writer 3.6 was installed by checking out the Fidus Writer github repository. Fidus Writer 3.7 can now also be installed directly using pip and that is now the recommended way to install it so the documentation refers to it. The old way still works, so you don't have to change your setup necessarily.

* All urls for external services to access are now prefixed `/api/`. So update callback urls you may have with oauth providers, etc. .

* `SERVER_INFO` is gone from the configuration.py file. Move all of your settings to the top level:

    Fidus Writer 3.6:

    > SERVER_INFO = {
    >     'CONTACT_EMAIL': 'email@mail.com',
    >     ...
    > }

   Fidus Writer 3.7:

   > CONTACT_EMAIL = 'email@mail.com'

* If you want to lint the code, the commands are now `lint_js` and `lint_py` instead of `check_js` and `check_py`. There is also a `lint` command that invokes both. Run them like this:

    > ./manage.py lint

* URLs that are handled by Django views and accesed by JavaScript are prefixed with `/api/` in 3.7. See also [https://github.com/fiduswriter/fiduswriter/wiki/Software-structure#url-routing](https://github.com/fiduswriter/fiduswriter/wiki/Software-structure#url-routing)

* The title of the bibliography ("Bibliography"/"Works Cited", etc.) is defined via the document template in 3.7. You will need to remove CSS rules in the document styles that refer to `.article-bibliography-header:before` and `.article-bibliography-header::before` which were used to define these up to version 3.6. Also, remove headings such as "Bibliography" from docx/odt template files. As these will now be inserted automatically with the bibliography if there are citation entries in the document.

* Tables containing data lists have changed their class from `fw-document-table` to `fw-data-table`. Only the document overview table now has the class `fw-document-table`.

* The sources have been moved to a new folder `fiduswriter`. So if under 3.6 you needed to run it by running:

     > cd fiduswriter
     > ./manage.py runserver

  The command is now:

     > cd fiduswriter/fiduswriter
     > ./manage.py runserver

If you have an installation that already is configured and has data, make sure to move the `configuration.py`-file and the `media`-folder into the inner fiduswriter folder.

* The `INSTALLED_APPS` setting in your `configuration.py` file is no longer an extension of an already existing setting. In `configuration.py` you should replace this:


      try:
          INSTALLED_APPS
      except NameError:
          INSTALLED_APPS = ()

      INSTALLED_APPS += (
          'one',
          'two',
          'three',
          ...
      )

With this:

      INSTALLED_APPS = [
          'one',
          'two',
          'three',
          ...
      ]

The same is true for MIDDLEWARE. Instead of

      MIDDLEWARE += [
          ...
      ]

Do:
     MIDDLEWARE = [
         ...
     ]

To remove an app that is automatically added to INSTALLED_APPS, you can remove it by adding it to REMOVED_APPS:

      REMOVED_APPS = [
          'django.contrib.admin',
      ]

There is currently no way to remove a middleware that is included by default.

* `./manage.py init` has been replaced by `./manage.py setup`. It can now be run any number of times without damaging an existing installation. It is automatically run when starting `./manage.py runserver` in DEBUG mode or if the setting `AUTO_SETUP` is set to true. The setting `AUTO_TRANSPILE` has been retired.

* The setting `SETTINGS_PATHS` has been removed. Delete it in your `configuration.py`.

* If you have "citation-api-import" in your INSTALLED_APPS, replace it with "citation_api_import".
