Several processes of the same Fidus Writer instance can run on the same server in order to be able to handle more users.
This is called horizontal scaling. This is a common setup for web applications that need to handle many users and it usually
involves using a load balancer in front of the web server.

In the case of Fidus Writer, some adjustments have to be made in order to work the way it is intended. Most of Fidus Writer
is stateless, but there are some parts that are not. The most important part is the websocket connection that is used to
communicate between the browser and the server. This connection is used to send changes to the server and to receive changes
from the server. If the server is running on multiple processes, the websocket connection has to be handled in a way that
the browser always connects to the same process while in the same document. This logic is built into Fidus Writer and should
therefore not be handled by the load balancer.

In the following example, we will use NGINX as a load balancer. Assuming that Fidus Writer and NGINX have been installed and
configured.

1. We first need to specify how many processes for Fidus Writer to run on. This is done by editing the
`configuration.py` file. The `PORTS` setting specifies on which ports the Fidus Writer processes will run. If you are running
the snap, the way to enter the configuration is to run `sudo fiduswriter.configure`.

A simple setting would be:

```python
PORTS = [8000, 8001, 8002, 8003]
```

This will make Fidus Writer run on four different ports. It is recommended to run on as many ports as you have CPU cores.

If you will use different ports externally, behind the load balancer, you need to specify both the internal and the external ports
like this:

```python
PORTS = [
    {"internal": 8000, "external": 9000},
    {"internal": 8001, "external": 9001},
    {"internal": 8002, "external": 9002},
    {"internal": 8003, "external": 9003}
]
```

You can even specify that you instead want to run each process on a different subdomain:

```python
PORTS = [
    {"internal": 8000, "external": "ws1.fiduswriter.com"},
    {"internal": 8001, "external": "ws2.fiduswriter.com"},
    {"internal": 8002, "external": "ws3.fiduswriter.com"},
    {"internal": 8003, "external": "ws4.fiduswriter.com"}
]
```

The external ports/domains will also have to be configure in the load balancer.

2a. The load balancer has to be configured to make sure that the websocket connection is handled correctly.
In the case of NGINX, a setup with different external ports would look like this:

```nginx

upstream backend {
      least_conn;
      server 127.0.0.1:8000;
      server 127.0.0.1:8001;
      server 127.0.0.1:8002;
      server 127.0.0.1:8003;
}

map $server_port $internal_port {
    9000 8000;
    9001 8001;
    9002 8002;
    9003 8003;
    default 8000;  # Fallback in case of an unexpected port
}

server {
      server_name www.fiduswriter.com;
      listen 9000 ssl;
      listen 9001 ssl;
      listen 9002 ssl;
      listen 9003 ssl;

      location /ws {
            proxy_pass http://127.0.0.1:$internal_port;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection "Upgrade";
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
      }
      ssl_certificate /etc/letsencrypt/live/www.fiduswriter.com/fullchain.pem; # managed by Certbot
      ssl_certificate_key /etc/letsencrypt/live/www.fiduswriter.com/privkey.pem; # managed by Certbot
      include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
      ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot
}

server {
      server_name www.fiduswriter.com;

      location /static/ {
          add_header 'Access-Control-Allow-Origin' 'https://www.fiduswriter.com';
          alias /home/fiduswriter/django-static/; # Set to your location of static files
          expires max;
      }

      location / {
          proxy_pass http://backend;
          proxy_set_header Host $host;
          proxy_set_header X-Real-IP $remote_addr;
          proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
          proxy_set_header X-Forwarded-Proto $scheme;

          # WebSocket support (nginx 1.4)
          proxy_http_version 1.1;
          proxy_set_header Upgrade $http_upgrade;
          proxy_set_header Connection "upgrade";
      }

    listen 443 ssl; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/fiduswriter.com/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/fiduswriter.com/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot
}

server {
    if ($host = www.fiduswriter.com) {
        return 301 https://$host$request_uri;
    } # managed by Certbot

      listen 80;
      server_name www.fiduswriter.com;
    return 404; # managed by Certbot
}
```

Note that `certbot` was used in order to get the SSL certificates. However, certbot really only added the
`ssl_certificate`/`ssl_certificate_key`/`include`/`ssl_dhparam` directives to the `/` location. These then had to be manually copied to the `/ws` location.

The rest of the configuration is what is needed for the load balancer to work correctly.

The `map` directive is used to map the external port to the
internal port.

The `least_conn` directive is used to make sure that the load balancer sends the request to the server with the least
connections. This is important to make sure that the websocket connection is handled correctly.

2b. If on the other hand you want to use different sub domains for each websocket, a configuration file could look like this:

```nginx

upstream backend {
     least_conn;
     server 127.0.0.1:8000;
     server 127.0.0.1:8001;
     server 127.0.0.1:8002;
     server 127.0.0.1:8003;
}

map $host $internal_port {
    ws1.fiduswriter.com 8000;
    ws2.fiduswriter.com 8001;
    ws3.fiduswriter.com 8002;
    ws4.fiduswriter.com 8003;
    default 8000;  # Fallback
}

server {
     server_name ws1.fiduswriter.com ws2.fiduswriter.com ws3.fiduswriter.com ws4.fiduswriter.com;

     location / {
            proxy_pass http://127.0.0.1:$internal_port;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection "Upgrade";
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }

        listen 443 ssl; # managed by Certbot
        ssl_certificate /etc/letsencrypt/live/fiduswriter.com/fullchain.pem; # managed by Certbot
        ssl_certificate_key /etc/letsencrypt/live/fiduswriter.com/privkey.pem; # managed by Certbot
        include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
        ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot
    }

    server {
        server_name fiduswriter.com;
        #error_page 400 401 402 403 404 405 500 501 502 503 504  @error_page;

        location     @error_page {
        rewrite ^  https://www.fiduswriter.org/temporarily-offline/;
        break;
    }

    location /static/ {
        add_header 'Access-Control-Allow-Origin' 'https://fiduswriter.com';
        alias /home/fiduswriter/django-static/;
        expires max;
    }

    location / {
        proxy_pass http://backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # WebSocket support (nginx 1.4)
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }

    listen 443 ssl; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/fiduswriter.com/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/fiduswriter.com/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot
}

server {
    if ($host = fiduswriter.com) {
        return 301 https://$host$request_uri;
    } # managed by Certbot

    listen 80;
    server_name fiduswriter.com;
    return 404; # managed by Certbot
}


server {
    if ($host = ws4.fiduswriter.com) {
        return 301 https://$host$request_uri;
    } # managed by Certbot


    if ($host = ws3.fiduswriter.com) {
        return 301 https://$host$request_uri;
    } # managed by Certbot


    if ($host = ws2.fiduswriter.com) {
        return 301 https://$host$request_uri;
    } # managed by Certbot


    if ($host = ws1.fiduswriter.com) {
        return 301 https://$host$request_uri;
    } # managed by Certbot


    listen 80;
    server_name ws1.fiduswriter.com ws2.fiduswriter.com ws3.fiduswriter.com ws4.fiduswriter.com;
    return 404; # managed by Certbot

}
```

Different from the above example with different external ports, certbot is able to fully manage this configuration setup.

3b. If you use different domains, you also need to modify the cookie settings to work correctly by adding this to your fiduswriter configuration file:

```py

DOMAIN = '.fiduswriter.com' # Change this to correspond to your domain. The period at the beginning marks that subdomains of fiduswriter.com will share the cookies
CSRF_COOKIE_DOMAIN = DOMAIN
SESSION_COOKIE_DOMAIN = DOMAIN
SESSION_COOKIE_NAME = "fidus_id" # Choose your own
CSRF_COOKIE_NAME = "fidus_csrf" # Choose your own


```
