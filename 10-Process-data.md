# Process data
Papys defines the process of a request until the response is sent to the client as a DAG. The division into individual, reusable steps in a clear process increases maintainability and speeds up development. This division of the steps means that it is sometimes necessary or useful for data (results) from previous steps to be made available to subsequent steps. The Request class provides the Request.process_data property for this purpose. process_data is a dict and enables data to be saved directly, which the subsequent step can then read directly via Request.process_data:

```python
import papys.core as papys
from papys.route import PRoute as R
from papys.actions.core import PAction as A
from papys.request_response import Request, Response
from papys.http_methods import GET
import papys.server as dev_server


def first_step(req: Request, resp):
    req.process_data["first-step-data"] = {"firstname": "John"}
    return 200, req, resp


def second_step(req: Request, resp: Response):
    resp.to_convert = {
        "firstname": req.process_data.get("first-step-data", {}).get(
            "firstname", "unknown"
        ),
        "lastname": "Doe",
    }
    return 200, req, resp


route = R("/process-data") >> [
    (GET, A("First step", first_step) >> [(200, A("Second step", second_step))])
]

papys.add_route(route)


def test_app(env, func):
    return papys.app(env, func)


dev_server.run(test_app)

```