Fidus Writer consists of Django and Tornado on the backend and a Single Page App (SPA) on the frontend. Django is used for the database connection, the database ORM, the administration interface and the overall application structure. Tornado is used mainly for websocket connections and proxy connections which allow the client (browser) to proxy a request to a third party site via the server.

Django also contains an extensive templating system, but this is not used much except for a single page on which the JavaScript SPA is hosted. 

## URL routing

Django has a routing system. This is only used partially. The page to be served on a particular URL is determined by three different routers in this order:

1. The tornado based router determined whether the URl starts with `/ws/` or `/proxy/`, in which case it will handle the URL. URLs starting with `/ws/documents/` will be handled by the `ws_views.py` file in the `document` app. `/proxy/bibliography/` will be handled by `proxy_views.py` in the `bibliography` folder. This connection between URL and Django app name happens automatically.

2. If a given URL is not handled by the tornado server, the Django routing system, in the form of `urls.py` files` is being consulted. Next to a few standard URLs such as `/robots.txt`, it handles URLs that start with `/api/`. The routes defined in `usermedia/urls.py` will be prefixed `/api/usermedia/`. Also in this case the connection between URL and Django app name is automatic.

3. If the URL isn't handled by the Django routing system either, it is forwarded to the JavaScript SPA router. It does not have a deterministic connection between Django app name and route names. It renders a 404 page if it doesn't recognize the URL either.

## Frontend code

The frontend code is inside of the individual folders. [django-npm-mjs](https://github.com/fiduswriter/django-npm-mjs) is used to make the frontend code behave similar to the backend code and to have it integrate across apps. It also makes sure that the JavaScript code is transpiled whenever necessary.