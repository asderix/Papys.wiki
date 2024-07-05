# Request class general
Reminder: A request object is created for each client request. This is passed to the action and hook function and is also expected back by these. Requests must always be treated as read-only. It contains information about the request. Exceptions are, for example, an initial hook, where the path property can be adjusted if necessary. Or another hook that supplements or changes path_variables. In addition, it is not recommended to make changes to the request object during the course of the DAG. Request has the following properties:

* path
* body_raw
* body_json
* body_str
* body_stream
* logger: PLogger
* path_variables
* process_data
* start_time
* process_id
* global_config
* server_name
* gateway_interface
* server_port
* remote_host
* content_length
* script_name
* server_protocol
* server_software
* request_method
* query_string
* query_string_dict
* remote_addr
* content_type
* http_host
* http_user_agent
* http_accept
* http_accept_language
* http_accept_encoding
* http_connection
* http_cookie
* parsed_cookie
* http_upgrade_insecure_requests
* http_sec_fetch_dest
* http_sec_fetch_mode
* http_sec_fetch_site
* http_sec_fetch_user
* http_priority
* user_info
* authentication_method
* authorization_header
* get_bearer_token (method)

The other most important of these are documented elsewhere.

# Request body: raw, json, str and stream
If a client sends you data, you have 4 options for accessing it:
* Request.body_raw
* Request.body_str
* Request.body_json
* Request.body_stream

## body_stream
Is the stream object as provided by the WSGI server.

## body_raw
Is the stream readed and UTF-8 encoded.

## body_str
Is body_raw explicitly converted as a string.

## body_json
Is body_raw loaded with json.loads: json.loads(req.body_raw).

## Example
```python
import papys.core as papys
from papys.route import PRoute as R
from papys.actions.core import PAction as A
from papys.request_response import Request, Response
from papys.http_methods import POST
import papys.server as dev_server

""" A json request - all bodies are available:

curl --location 'http://localhost:8000/read-post' \
--header 'Content-Type: application/json' \
--data-raw '{
    "username": "John Doe1",
    "email": "john@example.com"
}'

A text request - stream, raw and string are available:

curl --location 'http://localhost:8000/read-post' \
--header 'Content-Type: text/plain' \
--data 'My name is John Doe.'

A binary request - only stream is available:

curl --location 'http://localhost:8000/read-post' \
--header 'Content-Type: image/png' \
--data '@/path/image.png'
 """


def read_post(req: Request, resp: Response):
    stream = req.body_stream
    raw = req.body_raw
    string = req.body_str
    # Check for None before using it or set a empty object in case of None:
    json = req.body_json if req.body_json is not None else {}
    return 200, req, resp


route = R("/read-post") >> [(POST, A("Read posted data", read_post))]

papys.add_route(route)


def test_app(env, func):
    return papys.app(env, func)


dev_server.run(test_app)

```