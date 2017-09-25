Fidus Writer plugins are basically [Django Applications](https://docs.djangoproject.com/en/1.11/ref/applications/), but with some additions that make them work with the rest of Fidus Writer also in the frontend and on the tornado part of the backend.

This is the basic structure of a Fidus Writer plugin:
```
fiduswriter-APPNAME/
    LICENSE
    MANIFEST.in
    README.rst
    setup.py
    APPNAME/
        admin
        locale/
              ...
        migrations/
              ...
        models.py
        proxy_views.py
        
        static/
              js/
                   MAINFILE.es6.js
                   es6_modules/
                      plugins/
                          editor/
                               ...
                          bibliography-overview/
                               ...
                          citation-dialog/
                               ...
                          images-overview/
                               ... 
                          menu/
                               ...
                      ...
              ...
        templates/
              ...
        urls.py
        views.py
```

Most of these files have the same function as the files would have in Django applications. RThese are the differences:

## Backend

The file proxy_views.py creates Tornado views that can proxy another webpage in that they wait for the result from a third party site before responding. Check out any of the existing plugins to see how to do it.

## Frontend

The frontend is written entirely in ES6 JavaScript and transpiled to ES5 with `./manage.py transpile`. In order for the system to understand which is the main file and which are modules, you need to put the modules into the es6_moudles folder and give the main file the extension ",es6.js". The transpiling process will then create a file with the same name, but with the extension ".es5.js". Within the HTML templates, be sure to refer to the ".es5.js" version of the file.

Similarly to how you can import from other modules in Django in the backend, with our transpiling process, you can also do the same between different Django apps and Fidus Writer plugins in the frontend. SO if you need to include a function that is in a a core app of FIdus Writer, just refer to it in the import statement as if it were in the same app. For example, in the file `document/static/js/es6_modules/editor/index.js` we import the bibliography and image managers this way:

```
import {BibliographyDB} from "../bibliography/database"
import {ImageDB} from "../images/database"
```

If you need for other parts of Fidus Writer to include your app, you should add a file in one or several of the plugin folders. Look at the existing plugins for what code should be in those files.

## Activate plugin

Once you have imported the plugin into your Fidus Writer project (like any other third party Django app), you only need to take the original INSTALLED_APPS tuple from ./fiduswriter/setting.py and add "app-name" to your INSTALLED_APPS in the configuration.py file like this:

    INSTALLED_APPS = (
        ...
        'app-name',
    ) . 

NOTICE! Differently from Django apps, you cannot and don't have to set the url of your app. The prefix of the url is automatically `/APPNAME/` for regular views and `/proxy/APPNAME/` for proxy views.

## Install during development

During normal running of FW, users will likely install plugins via pipy. However, during development and debugging of a new plugin, you will likely want to constantly make changes to the plugin. So how do you go about that? The trick is to manually link the app dir into your fidus writer installation.

Say you have the checked out the fiduswriter main app github repository and the fiduswriter-languagetool plugin in your `~/src/` folder like this:

    ~/src/fiduswriter
    ~/src/fiduswriter-languagetool

You now enter the fiduswriter main app folder:

    cd ~/src/fiduswriter

And you create the link to the app holder within the fiduswriter-languagetool plugin repo:

    ln -s ../fiduswriter-languagetool/languagetool ./

You also add "languagetool" to the INSTALLED_APPS in your configuration.py file. 
