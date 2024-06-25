# Send cookie to client
To send a cookie to the client, the response object provides you with a corresponding method: "add_cookie". This method takes the name and value of the cookie as parameters. You also have the option of adding attributes. Attributes are specified properties, e.g. httpOnly, or sameSite (https://datatracker.ietf.org/doc/html/rfc6265#section-5.2). You add these attributes in the form of a list. However, it is easier to create these attributes using the "create_cookie_attributes" method:

```python
import papys.core as papys
from papys.route import PRoute as R
from papys.actions.core import PAction as A
from papys.request_response import Request, Response, COOKIE_SAME_SITE_LAX
from papys.http_methods import GET
import papys.server as dev_server


def set_cookies(req: Request, resp: Response):
    # A simple cookie without attributes:
    resp.add_cookie("simple_cookie", "simple_value")
    # A more complex cookie with attributes:
    resp.add_cookie(
        "complex_cookie",
        "complex_value",
        resp.create_cookie_attributes(
            http_domain="localhost",
            http_only=True,
            secure=True,
            same_site=COOKIE_SAME_SITE_LAX,
        ),
    )
    return 200, req, resp


route = R("/customer") >> [(GET, A("Set Cookies to the client", set_cookies))]

papys.add_route(route)


def test_app(env, func):
    return papys.app(env, func)


dev_server.run(test_app)

```

# Read cookie from client
To read a cookie from a client, the request object provides two methods. "http_cookie" returns the cookie string according to the http specification from the client. The "parsed_cookie" method provides a dict in which the cookie string has already been parsed. As a rule, you will probably access the value of a cookie via "parsed_cookie":

```python
import papys.core as papys
from papys.route import PRoute as R
from papys.actions.core import PAction as A
from papys.request_response import Request, Response, COOKIE_SAME_SITE_LAX
from papys.http_methods import GET
import papys.server as dev_server


def read_cookies(req: Request, resp: Response):
    resp.to_convert = {
        "cookieString": req.http_cookie,
        "cookieFromDict": req.parsed_cookie.get("complex_cookie", "na"),
    }
    return 200, req, resp


route = R("/customer") >> [(GET, A("Read Cookies from the client", read_cookies))]

papys.add_route(route)


def test_app(env, func):
    return papys.app(env, func)


dev_server.run(test_app)

```

# Delete cookie at client
To delete a cookie previously set at the client, the response object provides you with the "remove_cookie_from_client" method. This method takes the name of the cookie as an argument. In the background, this method sets the value of the cookie to an empty string and at the same time an expiration date is set in the past. This instructs the browser to remove the cookie:


```python
import papys.core as papys
from papys.route import PRoute as R
from papys.actions.core import PAction as A
from papys.request_response import Request, Response, COOKIE_SAME_SITE_LAX
from papys.http_methods import GET
import papys.server as dev_server


def remove_cookies(req: Request, resp: Response):
    resp.remove_cookie_from_client("simple_cookie")
    return 200, req, resp


route = R("/customer") >> [(GET, A("remove cookie from the client", remove_cookies))]

papys.add_route(route)


def test_app(env, func):
    return papys.app(env, func)


dev_server.run(test_app)

```
