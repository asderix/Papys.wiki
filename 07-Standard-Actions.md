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
The constructor of StaticJsonAction accepts a dict, which is saved 1:1 in the response. It is used for test purposes but can also be used productively if an endpoint is to return a static value.

```python
import papys.core as papys
from papys.route import PRoute as R
from papys.actions.statics import StaticJsonAction
from papys.http_methods import GET
import papys.server as dev_server


my_static_response = {
    "code": "200",
    "name": "Success",
    "description": "Return if a GET request was successful.",
}

route = R("/static-json") >> [
    (GET, StaticJsonAction("Return a static value", my_static_response))
]


papys.add_route(route)


def test_app(env, func):
    return papys.app(env, func)


dev_server.run(test_app)

```

## ErrorAction
To be able to classify the ErrorAction correctly, you need to take a brief look at the configuration options of Papys. There is the global setting: return_error500_body. With this setting, in the case of status code 500, the response body is overwritten with a JSON consisting of error code and error message. This can be used to prevent data from being accidentally sent to the client after an error 500 that should not be sent. However, there are also other errors than "server error" 500 and there are also scenarios for error 500 where you still want to send the response to the client. This is where the ErrorAction comes into play. This creates the same body as return_error500_body with error code and error message. However, this depends on whether Response.is_error = True. This means that it can be used independently of a status code. 
Please note that ErrorAction returns a status code 500 by default. So if you are handling a different error, make sure that you give ErrorAction the correct error code via the second parameter. It is also important to know that Papys does not return a body for status codes 4xx for security reasons. With a status code 422, for example, the client does not receive a error JSON response:

```python
import papys.core as papys
from papys.route import PRoute as R
from papys.actions.core import PAction as A
from papys.actions.error_handlers import ErrorAction
from papys.http_methods import GET
from papys.request_response import Response
import papys.server as dev_server


def action_with_err(req, resp: Response):
    resp.is_error = True
    resp.error = "This is a 422 error as example."
    return 422, req, resp


# Default, ErrorAction returns a status code 500:
route1 = R("/error-action-500") >> [
    (
        GET,
        A("Produce an error", action_with_err) >> [(422, ErrorAction("Handle error"))],
    )
]

# Client get no body in the response, http status code is set to 422:
route2 = R("/error-action-422") >> [
    (
        GET,
        A("Produce an error", action_with_err)
        >> [(422, ErrorAction("Handle error", {"success": 200, "error": 422}))],
    )
]

papys.add_route(route1)
papys.add_route(route2)


def test_app(env, func):
    return papys.app(env, func)


dev_server.run(test_app)

```

## PostBounceAction
PostBounceAction does what the name suggests. This action simply returns the body content of a post/put request 1:1 as a response. This action is only used for test purposes to test a flow or to have a testable intermediate status if not all logic of a DAG has been implemented yet.

```python
import papys.core as papys
from papys.route import PRoute as R
from papys.actions.mocks import PostBounceAction
from papys.http_methods import POST
import papys.server as dev_server


route = R("/post-bounce") >> [(POST, PostBounceAction("Just return the posted body"))]

papys.add_route(route)


def test_app(env, func):
    return papys.app(env, func)


dev_server.run(test_app)

```

## DummyAction
As you might expect, DummyAction does nothing. This action simply passes on the request and response unchanged, with the status code 200. It is mainly used as a placeholder if a necessary logic has not yet been implemented and the flow is to be tested as an intermediate result.

```python
import papys.core as papys
from papys.route import PRoute as R
from papys.actions.mocks import DummyAction
from papys.http_methods import GET
import papys.server as dev_server


route = R("/dummy-action") >> [(GET, DummyAction("Do nothing"))]

papys.add_route(route)


def test_app(env, func):
    return papys.app(env, func)


dev_server.run(test_app)

```

## Keycloak Management
Papys currently offers three actions that enable user management in Keycloak. This makes it easy for you to create a new user, change the password and delete the user. This means that you can easily offer your own flow and GUI for the user for these actions.

### KcAddUserAction
This action creates a user in Keycloak from the information in the body of the request. The action logs in to Keycloak as a client using the client credential flow. The access data is to be passed to the action as a parameter. Make sure that the client used in Keycloak has the necessary rights to create a user. Use this action with a POST or PUT (not recommended) request. Send a JSON body with at least the following attributes:

```json
{
    "username": "<username>",
    "email": "<email address>",
    "password": "<password"
}
```

### KcChangePwAction
This action change the password of a user. You must use a Keycloak authentication hook and the user must be logged in accordingly (recommended). A user can only change their own password. This action reads the calling user from the req.process_data dictionary. The action logs in to Keycloak as a client using the client credential flow. The access data is to be passed to the action as a parameter. Make sure that the client used in Keycloak has the necessary rights to change a user password. Use this action with a PUT or POST (not recommended) request. Send a JSON body with at least the following attribute:

```json
{
    "password": "<password"
}
```

### KcDeleteUserAction
This action delete a user. You must use a Keycloak authentication hook and the user must be logged in accordingly (recommended). A user can only delete himself. This action reads the calling user from the req.process_data dictionary. The action logs in to Keycloak as a client using the client credential flow. The access data is to be passed to the action as a parameter. Make sure that the client used in Keycloak has the necessary rights to delete a user.

### Full example
The following is a complete example that shows how to use all three actions. As always, don't store credentials in code.

```python
import papys.core as papys
import papys.server as dev_server
from papys.route import PRoute as R
from papys.http_methods import POST, PUT, DELETE
from papys.actions.keycloak_admin import KcAddUserAction as AddUser
from papys.actions.keycloak_admin import KcChangePwAction as ChangePw
from papys.actions.keycloak_admin import KcDeleteUserAction as DeleteUser
from papys.security import KcOidcAcfFactory


with KcOidcAcfFactory() as oidc:
    oidc.server_host = "https://example.com"
    oidc.callback_path = "/callback"
    oidc.login_path = "/login"
    oidc.logout_path = "/logout"
    oidc.auth_url = "https://your-keycloak.com/auth/realms/"
    oidc.client_id = "your-client-id"
    oidc.client_secret = "your-client-secret"
    oidc.realm = "your-realm"
    oidc.redirect_to_login = True
    oidc.app_redirect_url = "https://example.com"

oidc_guard = oidc.get_route_guard_hook()

addUserRoute = R("/user") >> [
    (
        POST,
        AddUser(
            "AddUser",
            {
                "client_id": "your-client-id",
                "client_secret": "your-client-secret",
                "realm": "papys-test",
                "kc_host": "https://your-keycloak-host.com",
            },
        ),
    )
]

changePwRoute = R("/user/pw", oidc_guard) >> [
    (
        PUT,
        ChangePw(
            "ChangeMyPw",
            {
                "client_id": "your-client-id",
                "client_secret": "your-client-secret",
                "realm": "papys-test",
                "kc_host": "https://your-keycloak-host.com",
            },
        ),
    )
]

deleteUserRoute = R("/user/delete", oidc_guard) >> [
    (
        DELETE,
        DeleteUser(
            "DeleteUser",
            {
                "client_id": "your-client-id",
                "client_secret": "your-client-secret",
                "realm": "papys-test",
                "kc_host": "https://your-keycloak-host.com",
            },
        ),
    )
]

papys.add_route(addUserRoute)
papys.add_route(changePwRoute)
papys.add_route(deleteUserRoute)

def test_app(env, func):
    return papys.app(env, func)


dev_server.run(test_app)

```

You can check this API with the following API calls:

Add user:

```bash
curl --location 'http://localhost:8000/user' \
--header 'Content-Type: application/json' \
--header 'Cookie: access_token=YOUR-ACCESS-TOKEN' \
--data-raw '{
    "username": "the-username",
    "email": "info@example.com",
    "password": "The_secure_Password"
}'
```

Change password:

```bash
curl --location --request PUT 'http://localhost:8000/user/pw' \
--header 'Content-Type: application/json' \
--header 'Cookie: access_token=YOUR-ACCESS-TOKEN' \
--data '{
    "password": "The_new_secure_Password"
}'
```

Delete user:

```bash
curl --location --request DELETE 'http://localhost:8000/user/delete' \
--header 'Cookie: access_token=YOUR-ACCESS-TOKEN'
```