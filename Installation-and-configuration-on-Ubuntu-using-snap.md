First install the Fidus Writer snap:

    sudo snap install fiduswriter

This makes you be able to run Fidus Writer on port 4386. To serve Fidus Writer to the internet, follow these instructions.

## Set up an admin account

After installing the Fidus Writer snap, on the command line, run this on the command line:

```
sudo fiduswriter.createsuperuser
```

## Activate plugins

The Fidus Writer snap comes with all generic plugins hosted in the fiduswriter organization. In order to activate a plugin run `sudo fiduswriter.configure` and remove the `#` mark at the start of the line of the plugin you want under `INSTALLED_APPS`. For example, if you want to activate the `book` and `ojs` plugins and none of the other plugins, change the text in the editor to this:

```python
...
INSTALLED_APPS = [
    # 'user_template_manager',
    'book',
    # 'citation_api_import',
    # 'languagetool',
    'ojs',
    # 'phplist',
    # 'gitrepo_export',
    # 'website',
]
...
```  

You can leave the editor by pressing CTRL+X, answer "Y" when asked whether to save the file and then wait while migrations are run and JavaScript files transpiled.

## Allow access from other computers

Initially, you can only access the Fidus Writer installation from the same machine that you run it on. If you want to allow access from other parts of the internet or your local area network, do the following:

1. Edit the Fidus Writer configuration:

     > `sudo fiduswriter.configure`

2. Move the arrow keys downward until you find the section called `ALLOWED_HOSTS`. Add your domain name or IP number to it. For example like this:

     > ALLOWED_HOSTS = [
     >    'myfiduswriter.com',
     >    '193.75.75.193',
     > ]

3. Continue moving down through the file until you find the section called `CSRF_TRUSTED_ORIGINS`. Also add your domain name or IP number there. Note that you also need to add whether you use HTTP or https there. An entry can for example look like this:

     > CSRF_TRUSTED_ORIGINS = [
     >    'https://myfiduswriter.com',
     >     'http://193.75.75.193',
     > ]

4. Exit the configuration editor by hitting CTRL+X and accepting for the new configuration to be saved.

5. Set up an NGINX proxy server (see below) or, if you want to make the server available by IP within the same local network, reenter the configuration editor and add this setting:

     > LISTEN_TO_ALL_INTERFACES = True

## Proxy Fidus Writer on port 80 using nginx

1. Install nginx:

    > `sudo apt install nginx`

2. Add a configuration file for fidus, where `[SERVER_ADDRESS]` is the address of your server:

    `/etc/nginx/sites-available/fidus`:

        server {
            listen 80;
            listen [::]:80; # IPV6
            server_name [SERVER_ADDRESS];

            location /static/ {
                alias /var/snap/fiduswriter/current/static-collected/;
                expires max;
            }

            location / {
                proxy_pass http://127.0.0.1:4386;
                proxy_set_header X-Real-IP $remote_addr;
                proxy_set_header Host $host;
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
                proxy_set_header X-Forwarded-Proto $scheme;

                 # WebSocket support (nginx 1.4)
                proxy_http_version 1.1;
                proxy_set_header Upgrade $http_upgrade;
                proxy_set_header Connection "upgrade";
                client_max_body_size 8M;
            }

        }

3. Create a link inside of `/etc/nginx/sites-enabled/`:

    > `sudo ln -s /etc/nginx/sites-available/fidus /etc/nginx/sites-enabled/fidus`

4. Restart nginx:

    > `sudo service nginx restart`

5. Run the Fidus Writer configuration tool and add the SERVER_ADDRESS as one of the accepted addresses of the page in ALLOWED_HOSTS in the fidus writer configuration:

    > `sudo fiduswriter.configure`

6. Block access to port 4386 from the outside:

    > `sudo ufw deny 4386`

## Proxy over Https using a free certificate from letsencrypt

1. Set up proxying over NGINX using the above instructions.

2. Install certbot:

    > `sudo apt install certbot python3-certbot-nginx`

3. Apply and install a certificate:

    > `sudo certbot --nginx -d [SERVER_ADDRESS]`

4. Answer the various questions certbot asks you.

5. Run `fiduswriter.configure` and ensure that the configuration contains this setting:

```
ACCOUNT_DEFAULT_HTTP_PROTOCOL = 'https'
```

## Adding Two factor authentication to the admin page

1. Run the Fidus Writer configuration tool:

    > `sudo fiduswriter.configure`

2. Enable these two lined in INSTALLED_APPS:

```
   'django_otp',
   'django_otp.plugins.otp_totp',
```
As well as these lines:
```

MIDDLEWARE = [
   'django.contrib.auth.middleware.AuthenticationMiddleware',
   'django_otp.middleware.OTPMiddleware'
]

OTP_TOTP_ISSUER = 'Fidus Writer' # Add your own organization here
```

3. Log into the admin interface at [http://localhost:4386/admin/](http://localhost:4386/admin/). Unter "TOTP devices" click add and create an entry for your Google Authenticator.

4. Scan the qrcode that appears on the screen with your phone.

5. Run the Fidus Writer configuration tool again:

    > `sudo fiduswriter.configure`

6. Create a file `/var/snap/fiduswriter/current/two_factor_authentication.py` and add this content to it:
from django.contrib.admin.apps import AdminConfig

class FidusConfig(AdminConfig):
    default_site = 'django_otp.admin.OTPAdminSite'

7. Enable these lines INSTALLED_APPS:
```
'two_factor_authentication.FidusConfig',
```
And also enable this line:
```
REMOVED_APPS = ['django.contrib.admin']
```

## Disable languagetool or use languagetool running on a different server:

1. Run the Fidus Writer configuration tool again:

    > `sudo fiduswriter.configure`

2. Remove `LT_PORT` or set it to False if you don't want to run languagetool on this machine. Set it to another value to change its port value. If you disabled the port, also remove the corresponding plugin from `INSTALLED_APPS` or add the address of another languagetool instance as `LT_URL`.