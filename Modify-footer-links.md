The footer links are shown on all the pages before logging in. You can either use the default footer links that are automatically translated, or you can use your own custom footer links that cannot be translated. You cannot use a combination of both.

By default the default footer links will be shown. If you want to use your own, set these in the configuration file. 

If using the Snap, the procedure is this:

1. Run `sudo fiduswriter.configure`.

2. In the editor that shows up, add the configuration for the links:

```py
FOOTER_LINKS = [
    {
        "text": "Terms and Conditions",
        "link": "/pages/terms/"
    },
    {
        "text": "Privacy policy",
        "link": "/pages/privacy/"
    },
    {
        "text": "Equations and Math with MathLive",
        "link": "https://github.com/arnog/mathlive#readme",
        "external": True
    },
    {
        "text": "Citations with Citation Style Language",
        "link": "https://citationstyles.org/",
        "external": True
    },
    {
        "text": "Editing with ProseMirror",
        "link": "https://prosemirror.net/",
        "external": True
    }
]
```

3. Modify the list of links as you want. For example, if you have created a flat page with URL "/impressum/" and you want a link to it at the bottom, add this to the list of links:

```py
{
    "text": "Impressum",
    "link": "/pages/impressum/"
},
```

4. Exit the editor by hitting CTRL+X

5. Wait for the site to recompile.