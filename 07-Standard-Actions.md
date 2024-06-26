# Introduction
An action is a class that implements a defined process method. You can implement your own such classes and this is useful for certain tasks. For general recurring tasks, Papys provides standard actions that can be used easily and in many cases configuratively.

## PAction
PAction is the base class that you can derive. You can also use this class directly with a function. The constructor accepts a function. This allows you to define your own action without having to implement an entire class. It is often sufficient to implement the business logic in a function:

```python
import papys.core as papys
from papys.route import PRoute as R
from papys.actions.core import PAction as A
from papys.request_response import Request, Response
from papys.http_methods import GET
import papys.server as dev_server


def my_business_logic(req: Request, resp: Response):
    # Your business logic code here ...
    return 200, req, resp


route = R("/") >> [(GET, A("My business logic", my_business_logic))]

papys.add_route(route)


def test_app(env, func):
    return papys.app(env, func)


dev_server.run(test_app)

```

## RedirectAction
RedirectAction does what the name suggests. It sends the client a redirect instruction. The constructor takes the URL that is to be sent to the client as a redirect. By default, the redirect is sent with an http status code 302. However, you can define a different code via optional parameters. ![MDN doc](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status#redirection_messages). You can also specify which status code should be returned in the event of an error. The default is 500.

```python
import papys.core as papys
from papys.route import PRoute as R
from papys.actions.flows import RedirectAction
from papys.http_methods import GET
import papys.server as dev_server

# Remark: The example.com URL doesn't work. Yout get 404 or 500.
# But you see that the redirect to this URL works.

route1 = R("/302") >> [
    (GET, RedirectAction("302 redirection", "https://example.com/302"))
]
route2 = R("/307") >> [
    (GET, RedirectAction("307 temporary redirection", "https://example.com/307", 307))
]
route3 = R("/301") >> [
    (
        GET,
        RedirectAction(
            "301 moved permanently", "https://example.com/301", 301, {"error": 404}
        ),
    )
]

route4 = R("/302/err404") >> [
    (
        GET,
        RedirectAction(
            "302 redirection with error 404",
            "https://example.com/302/err404",
            status_codes={"error": 404},
        ),
    )
]

papys.add_route(route1)
papys.add_route(route2)
papys.add_route(route3)
papys.add_route(route4)


def test_app(env, func):
    return papys.app(env, func)


dev_server.run(test_app)

```

## JsonRespValidatorAction
A JSON schema can be passed to the constructor of JsonRespValidatorAction. The action validates the body of the response against the JSON schema. The body of the response is determined by the response object as follows: If the Response.to_convert property is present, it is validated against to_convert. If to_convert is not present, it is validated against the Respsone.json property.

```python
import papys.core as papys
from papys.route import PRoute as R
from papys.actions.statics import StaticJsonAction as JsonA
from papys.actions.schema_validators import JsonRespValidatorAction as RespV
from papys.actions.error_handlers import ErrorAction
from papys.http_methods import GET
import papys.server as dev_server


my_json_schema = {
    "type": "object",
    "properties": {
        "name": {"type": "string"},
        "email": {"type": "string"},
    },
    "required": ["name"],
    "additionalProperties": False,
}

route1 = R("/validate-true") >> [
    (
        GET,
        JsonA("Set a correct body", {"name": "John Doe", "email": "john@example.com"})
        >> [(200, RespV("Validate response", my_json_schema))],
    )
]

route2 = R("/validate-false") >> [
    (
        GET,
        JsonA(
            "Set an incorrect body",
            {"username": "John Doe", "email": "john@example.com"},
        )
        >> [
            (
                200,
                RespV("Validate response", my_json_schema)
                >> [(500, ErrorAction("Handle schema error"))],
            )
        ],
    )
]


papys.add_route(route1)
papys.add_route(route2)


def test_app(env, func):
    return papys.app(env, func)


dev_server.run(test_app)

```

## JsonReqValidatorAction
A JSON schema can be passed to the constructor of JsonReqValidatorAction. The action validates the body of the request against the JSON schema. The body of the request from Request.body_json property.

```python
import papys.core as papys
from papys.route import PRoute as R
from papys.actions.statics import StaticJsonAction as JsonA
from papys.actions.schema_validators import JsonReqValidatorAction as ReqV
from papys.actions.mocks import PostBounceAction as PostBounce
from papys.actions.error_handlers import ErrorAction
from papys.http_methods import POST
import papys.server as dev_server


my_json_schema = {
    "type": "object",
    "properties": {
        "name": {"type": "string"},
        "email": {"type": "string"},
    },
    "required": ["name"],
    "additionalProperties": False,
}

""" Valid post request:

curl --location 'http://localhost:8000/validate-input' \
--header 'Content-Type: application/json' \
--data-raw '{
    "name": "John Doe",
    "email": "john@example.com"
}'

Invalid post request:

curl --location 'http://localhost:8000/validate-input' \
--header 'Content-Type: application/json' \
--data-raw '{
    "username": "John Doe",
    "email": "john@example.com"
}' """

route = R("/validate-input") >> [
    (
        POST,
        ReqV("Validate input", my_json_schema)
        >> [
            (200, PostBounce("Valid, just return the post body")),
            (500, ErrorAction("Invalid, handle validation error")),
        ],
    )
]


papys.add_route(route)


def test_app(env, func):
    return papys.app(env, func)


dev_server.run(test_app)

```

## StaticJsonAction

```python

```

## ErrorAction

```python

```

## PostBounceAction

```python

```

## DummyAction

```python

```