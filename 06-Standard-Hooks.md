# Introduction
Hooks are used to perform actions for a specific route - and all sub-routes - before the actual action is executed. A hook can also prevent the action from being executed at all and terminate the DAG. There are currently 2 standard hooks.

## FunctionHook
The FunctionHook makes it possible to implement a hook with just one function, analogous to the action, without having to implement a separate PHook class. To do this, the FunctionHook only needs to be passed a function with the following signature: req, res -> bool, int, req, resp:

```python
import papys.core as papys
from papys.route import PRoute as R
from papys.actions.mocks import DummyAction
from papys.request_response import Request, Response
from papys.http_methods import GET
from papys.hooks import FunctionHook
import papys.server as dev_server


def my_hook_function(req: Request, resp: Response):
    # Write your hook functionality here ...
    return True, 200, req, resp


route = R("/customer", FunctionHook(my_hook_function)) >> [(GET, DummyAction())]

papys.add_route(route)


def test_app(env, func):
    return papys.app(env, func)


dev_server.run(test_app)

```

## ParaMapHook
A mapping of parameter variables can be defined declaratively using the ParaMapFunction. Existing variables can be added with a new name or completely new variables can be created with new values. This is particularly useful if routes are reused and the logic of the routes is dependent on certain variable names being available that may (have to) be defined differently by higher-level routes. The ParaMapFunction Hook accepts dict. Key = variable name. Value = Value. If the value is specified in curly brackets: {name}, the value of this variable is set. Without brackets, the value is set as it stands.

```python
import papys.core as papys
from papys.route import PRoute as R
from papys.actions.core import PAction as A
from papys.request_response import Request, Response
from papys.http_methods import GET
from papys.hooks import ParaMapHook
import papys.server as dev_server

my_mapping = {
    "new_name_for_customer_id": "{customer_id}",
    "a_new_variable": "New value",
}


def show_variable(req: Request, resp: Response):
    resp.to_convert = {
        "customerId": req.path_variables.get("customer_id", "not found"),
        "newNameForCustomerId": req.path_variables.get(
            "new_name_for_customer_id", "not found"
        ),
        "aNewVariable": req.path_variables.get("a_new_variable", "not found"),
    }
    return 200, req, resp


route = R("/customer/{customer_id}", ParaMapHook(my_mapping)) >> [
    (GET, A("Show the mapped variables", show_variable))
]

papys.add_route(route)


def test_app(env, func):
    return papys.app(env, func)


dev_server.run(test_app)

```
