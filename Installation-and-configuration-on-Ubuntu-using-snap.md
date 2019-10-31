First install the Fidus Writer snap:

    sudo snap install fiduswriter

This makes you be able to run Fidus Writer on port 4386. To serve Fidus Writer to the internet, follow these instructions.

## Proxy Fidus Writer on port 80 using nginx

1. Install nginx:

    > `sudo apt-get install nginx`

2. Add a configuration file for fidus, where `[SERVER_ADDRESS]` is the address of your server:

    `/etc/nginx/sites-available/fidus`:

        server {
            listen 80;
            server_name [SERVER_ADDRESS];
            location / {
                proxy_pass http://127.0.0.1:4386;
                proxy_set_header X-Real-IP $remote_addr;
                proxy_set_header Host $host;
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

                 # WebSocket support (nginx 1.4)
                proxy_http_version 1.1;
                proxy_set_header Upgrade $http_upgrade;
                proxy_set_header Connection "upgrade";
            }

        }

3. Create a link inside of `/etc/nginx/sites-enabled/`:

    > `sudo ln -s /etc/nginx/sites-available/fidus /etc/nginx/sites-enabled/fidus`

4. Restart nginx:

    > `sudo service nginx restart`

5. Run the Fidus Writer configuration tool and add the SERVER_ADDRESS as one of the accepted addresses of the page in ALLOWED_HOSTS in the fidus writer configuration:

    > `sudo fiduswriter.configure`

## Serve static files with never-expire headers on NGINX.

1. Run the Fidus Writer configuration tool and specify where static files are to be collected:

    > `sudo fiduswriter.configure`

Uncomment the part about STATIC_ROOT and specify the directory like this:

        STATIC_ROOT = '/home/ubuntu/django-static/'

2. In `/etc/nginx/sites-available/fidus` add information directives to serve the static files directly with a never expire header:

        location /static/ {
            alias /home/ubuntu/django-static/;
            expires max;
        }

4. Restart NGINX:

    > `sudo service nginx restart`

## Proxy over Https using a free certificate from letsencrypt

1. Install letsencrypt:

    > `sudo git clone https://github.com/letsencrypt/letsencrypt /opt/letsencrypt`

2. Create a dir for letsencrypt:

    > `mkdir /home/ubuntu/letsencrypt`

3. Change your nginx configuration to be able to receive letsencrypt requests:

    `/etc/nginx/sites-available/fidus`:

        server {
            listen 80;
            server_name [SERVER_ADDRESS];

            location /.well-known/acme-challenge {
                root /home/ubuntu/letsencrypt;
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
            }

        }

4. Restart nginx:

    > `sudo service nginx restart`

5. Set a locale temporarily (due to bug in Ubuntu 16.04)

    > export LC_ALL="C"

6. Initiate certification process/installation:

    > `sudo /opt/letsencrypt/letsencrypt-auto certonly`

    Choose: `Place files in webroot directory (webroot)` -> [SERVER_ADDRESS] -> `Enter a new web root` -> `/home/ubuntu/letsencrypt`

7. Start crontab editor:

    > `sudo crontab -e`

8. In the editor, add lines for getting new certificate and restarting nginx:

        30 2 * * 1 /opt/letsencrypt/letsencrypt-auto renew --webroot-path /home/ubuntu/letsencrypt >> /var/log/le-renew.log
        35 2 * * 1 /etc/init.d/nginx reload

9. Change nginx configuration file:

    `/etc/nginx/sites-available/fidus`:

        server {
            listen 443;
            server_name [SERVER_ADDRESS];

            ssl on;
            ssl_certificate /etc/letsencrypt/live/[SERVER_ADDRESS]/fullchain.pem;
            ssl_certificate_key /etc/letsencrypt/live/[SERVER_ADDRESS]/privkey.pem;

            location /.well-known/acme-challenge {
                root /home/ubuntu/letsencrypt;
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
            }

        }

        server {
            listen 80;
            server_name [SERVER_ADDRESS];
            return 301 https://$host$request_uri;
        }

10. Restart nginx:

    > `sudo service nginx restart`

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

6. Enable these lines INSTALLED_APPS:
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