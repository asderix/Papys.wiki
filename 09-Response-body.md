# Response class general
Reminder: The respsone object is created for each client request and transferred to the action and hook function as a parameter and also expected back again. It is used to store all the necessary information that is to be sent back to the client. In addition to the necessary properties, it also offers 2-3 auxiliary methods. The properties are:

* status_code
* content_type
* json
* to_convert
* is_error
* error
* headers
* cookies

Useful methods are:

* set_header
* add_cookie
* create_cookie_attribute
* remove_cookie_from_client
* reset_content

The other most important of these properties and methods are described in detail elsewhere.

# Response body: json, to_convert and custom_bytearray
You have three options for defining the content that you want to send back to the client:

* Response.json
* Response.to_convert
* Response.custom_bytearray

## json
json expects a formatted correct JSON string, which can be sent directly as it is as a response. Papys only makes sure that the string is UTF-8 encoded. Otherwise it will be sent to the client unchanged.

## to_convert
to_convert expects a dict, which can be converted into a JSON string as follows: json.dumps(resp.to_convert).

## custom_bytearray
Expects a bytearray, which is sent 1:1 to the client.

## Sequence
If json is available, Papys takes json. If json is not present, Papys takes to_convert. If to_convert is also not available, Papys takes custom_bytearray.

## Recommendation
Use to_convert if you can provide a compatible dict that can be converted to a JSON with json.dumps. If this is not possible, implement your own converter and supply json directly if the return value is a JSON. Only use customer_bytearray if the return value is not a JSON. Make sure that you set the correct content type with Response.content_type for the client in this case.

```python
import papys.core as papys
from papys.route import PRoute as R
from papys.actions.core import PAction as A
from papys.request_response import Response
from papys.http_methods import GET
import papys.server as dev_server


def use_json(req, resp: Response):
    resp.json = '{ "name": "John Doe", "email": "john@example.com" }'
    return 200, req, resp


def use_to_convert(req, resp: Response):
    resp.to_convert = {"name": "John Doe", "email": "john@example.com"}
    return 200, req, resp


def use_custom_bytearray(req, resp: Response):
    resp.custom_bytearray = b"His name is John Doe, email is john@example.com"
    resp.content_type = "text/plain"
    return 200, req, resp


route1 = R("/json") >> [(GET, A("json example", use_json))]
route2 = R("/to_convert") >> [(GET, A("to_convert example", use_to_convert))]
route3 = R("/custom_bytearray") >> [
    (GET, A("custom_bytearray example", use_custom_bytearray))
]

papys.add_route(route1)
papys.add_route(route2)
papys.add_route(route3)


def test_app(env, func):
    return papys.app(env, func)


dev_server.run(test_app)

```
