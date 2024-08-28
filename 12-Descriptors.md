# General
Descriptors in Pyhton are helpful, they allow a certain kind of aspect-oriented programming. An action for Papys has a clear signature. A request and response are passed and a code and another request and response are expected as the return value. This allows Papys to control the flow. However, this function or method signature is very specific and requires more code, so-called boilerplate code. Imagine a function that only needs a customerId from the path as a parameter and returns a dictionary. Errors should be intercepted and returned as code 500. This is exactly where the Papys descriptor papys_action comes into action. With this descriptor you can define your function or method as you wish and can pass the information you need as a parameter. You simply return the object as the return value, without code, request and response.

# Performance
Please note that descriptors in Python generally have a negative impact on performance. This is simply because it causes additional function calls. It is therefore important to weigh up the simplicity of the code, its maintainability and the speed of execution. If it is a function that is called several times every second and needs to provide an answer as quickly as possible, a classic implementation may be more sensible.

# Parameters
The descriptor papys_action has the following parameters, all of which are optional:
## param
This parameter defines the parameters that are passed to your function. You can use the following defined parameters:
- REQUEST: Set the Request object.
- REQUEST_BODY_JSON: Set the body from the Request as JSON.
- REQUEST_BODY_RAW: Set the body from the Request in raw, as it is.
- REQUEST_BODY_STRING: Set the body from the Request as str.
- REQUEST_BODY_STREAM: Set the body from the Request as stram.
- RESPONSE: Set the Response object.
- LOGGER: Set the logger form Request.logger.
- USER_INFO: Set the UserInfo object from Request.user_info.
If you do not use a standard parameter, the value is determined in the following order:
- Path variable
- Process data
- Query parameter

## succ_code
Defines the code that is returned if there is no error. Default is 200.

## error_code
Defines the return code if an error has occurred. The default is 500.

# return_mimetype:
Defines the mime type of the return value that is sent to the client. The default is application/json.

# Return value logic
Papys evaluates the return value of the function and sets this as the return value to the response object in this order:
- str
- dict
- bytearray
If it is a different type, no return value is set.

# Error handling
Papys catches errors in the function, logs them, sets is_error from Response to True and the error value. The return value is according to error_code (default 500). In order to give differentiated return codes depending on the type of error, you have the option of throwing your own exception of the type PapysActionException. You can give this an error code, which is then used by Papys as the return code.

# Full example
Below you can see a complete example of the possibilities of the papys_action descriptor.

```python
import papys.core as papys
import papys.server as dev_server
from papys.route import PRoute as R
from papys.actions.core import PAction as A
from papys.request_response import Request, Response
from papys.http_methods import GET, PUT
from papys.actions.decorators import (
    papys_action,
    ActionParameter as ap,
    PapysActionException,
)


@papys_action(
    param={
        "id": "my_id",
        "ref": "ref",
        "req": ap.REQUEST,
        "req_body": ap.REQUEST_BODY_JSON,
        "resp": ap.RESPONSE,
        "log": ap.LOGGER,
        "user": ap.USER_INFO,
    },
    succ_code=200,
    error_code=500,
    return_mimetype="application/json",
)
def deco_test(
    id: str, ref: str, req: Request, req_body: str, resp: Response, log, user
):
    if id == "123":
        raise PapysActionException(
            "Some error with return code 402. Overrides error_code.", 402
        )

    return {
        "id": id,
        "myRef": ref,
        "req": req.http_accept_encoding,
        "resp": resp.content_type,
        "requestBody": req_body,
        "log": log.log_warning("Hello World!"),
        "user": user,
    }


route = R("/deco-test/{my_id}") >> [
    (GET, A("Test Decorator", deco_test)),
    (PUT, A("Test Decorator", deco_test)),
]

papys.add_route(route)


dev_server.run()

```
# Easy example
The following is a minimalist example of the use of papys_action. Only one parameter is used and all options are default:

```python
import papys.core as papys
import papys.server as dev_server
from papys.route import PRoute as R
from papys.actions.core import PAction as A
from papys.http_methods import GET
from papys.actions.decorators import papys_action


@papys_action(
    param={
        "id": "my_id",
    },
)
def deco_test(id: str):
    return {
        "id": id,
    }


route = R("/deco-test/{my_id}") >> [
    (GET, A("Test Decorator", deco_test)),
]

papys.add_route(route)


dev_server.run()

```

