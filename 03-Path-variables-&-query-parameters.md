# Path variables
You can define variables in a path. You do this with curly brackets {}. The text in them corresponds to the variable name, e.g: {customer_id}. The variable with the value as a string is available in the request object. The "path_variables" property provides a dict for this purpose. Key = variable name, Value = value of the variable:

```python
import papys.core as papys
from papys.route import PRoute as R
from papys.actions.core import PAction as A
from papys.request_response import Request, Response
from papys.http_methods import GET
import papys.server as dev_server


def read_path_variable(req: Request, resp: Response):
    resp.to_convert = {"customerId": req.path_variables.get("customer_id", "")}
    return 200, req, resp


route = R("/customer/{customer_id}") >> [
    (GET, A("Read Path-Variable", read_path_variable))
]

papys.add_route(route)


def test_app(env, func):
    return papys.app(env, func)

dev_server.run(test_app)

```

# Query parameters
You can read the values from a query string via the request object. You have two options for this. The "query_string" property returns the original string of the client. The "query_string_dict" property provides you with a parsed dict with Key = Name and Value = Value of the parameters. As a rule, you will probably access a searched value directly via "query_string_dict":

```python
import papys.core as papys
from papys.route import PRoute as R
from papys.actions.core import PAction as A
from papys.request_response import Request, Response
from papys.http_methods import GET
import papys.server as dev_server


def read_query_string(req: Request, resp: Response):
    resp.to_convert = {"customerId": req.query_string_dict.get("customer_id", "")}
    return 200, req, resp

# Call with: GET http://localhost:8000/customer?customer_id=123
route = R("/customer") >> [
    (GET, A("Read Query-String", read_query_string))
]

papys.add_route(route)


def test_app(env, func):
    return papys.app(env, func)

dev_server.run(test_app)

```
