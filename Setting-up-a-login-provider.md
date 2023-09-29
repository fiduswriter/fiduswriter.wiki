We are using Django-allauth for logins. Read the instructions for individual login providers here: https://django-allauth.readthedocs.io/en/latest/socialaccount/providers/index.html

The redirect URI needs to be modified slightly from the one listed in the django-allauth documentation. The format is:

    /api/github/github/login/callback/

So for example in the case of Github for fiduswriter.com, it will be:

    https://www.fiduswriter.com/api/github/github/login/callback/