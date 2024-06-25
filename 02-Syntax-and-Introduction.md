# Syntax & components
The syntax is very simple. There are two main components, routes and actions. Routes are connected with the or (|) operator. Actions are connected with the right-shift operator (>>). Schematically: Route1 | Route2 >> Action1 >> Action2. This is already the basic structure.

## Route
The PRoute class takes the path as an argument and optionally a hook (more on hooks later). The path can be a complete path or a partial path. You can use regular expressions (regex) and placeholders (variables) in the form {name} in the path. To add an action to a route, the following syntax is used: Route >> [ ( http-method:str, Action:PAction) ]. The right-shift operator is used to assign a list of tuples from the http method (GET, POST, PUT, DELETE) and the action to the route. Example:
```python
route >> [ ("GET", action1), ("POST", action2) ]
```
Each http method should occur a maximum of once.

## Action
The PAction class optionally accepts a string. This is only for the readability of your code. You can give the action a descriptive name. PAction also takes a function as an argument. This is executed in the step and has the following signature: Arguments: Request, Response. Return value: Tuple with status code (number), request, response. You have two options for implementing actions: 1) You implement the logic in a function, use PAction directly and pass the function. 2) You derive from the PAction class and implement your own class. You only need to overwrite the “process” method. An action is assigned to another action using the following syntax: Action >> [ ( status:int, Action:PAction) ]. The status is preferably a valid http status code, but does not have to be. Example:
```python
action >> [ (200, action1), (500, action2) ]
```
Each status should occur a maximum of once.

## Deciding which node
Which action is executed after which action depends on the status code. An action has the return signature as described: status code, request, response. Accordingly, a sub-action is executed if it has a matching status code. Let's take a look at a concrete example:

```python
import papys.core as papys
import papys.server as dev_server
from papys.route import PRoute as R
from papys.actions.core import PAction as A
from papys.actions.statics import StaticJsonAction as JsonA
from papys.http_methods import GET


def example(req, resp):
    return 200, req, resp


route = R("/hello") >> [
    (
        GET,
        A("Always 200", example)
        >> [
            (200, JsonA("Greet", {"message": "Hello world!"})),
            (500, JsonA("Never", {"message": "Never"})),
        ],
    )
]

papys.add_route(route)


def test_app(env, func):
    return papys.app(env, func)


dev_server.run(test_app)
```
The example function just return the code 200. The "Greet" action, which is defined with status code 200, is therefore always executed. The DAG ends as soon as no more actions are executed. To summarize: The previous function determines with the return value (first value in the tuple) which of the sub-actions is subsequently executed.

## Basic example
Let's have a look at a basic example with a given DAG:
\
\
![image](https://papys.asderix.com/img/papys_doku_process_2.png)
\
We can implement this DAG as follows:

```python
import papys.core as papys
import papys.server as dev_server
from papys.route import PRoute as R
from papys.actions.statics import StaticJsonAction as JsonA
from papys.actions.schema_validators import JsonRespValidatorAction as JsonValidator
from papys.actions.error_handlers import ErrorAction
from papys.http_methods import GET


json_schema = {
    "type": "object",
    "properties": {
        "message": {"type": "string"},
        "number": {"type": "integer"},
    },
    "required": ["message"],
}

route = R("/document") >> [
    (
        GET,
        JsonA("Read Data", {"message": "Just an example"})
        >> [
            (
                200,
                JsonValidator("Validate JSON", json_schema)
                >> [(500, ErrorAction("Handle Validation Error"))],
            ),
            (500, ErrorAction("Handle Error")),
        ],
    )
]

papys.add_route(route)

dev_server.run()
```
\
As you can see, the nesting of actions along a DAG is very intuitive.

## Reusability
Reusability is an important component of Papys. Not all API frameworks offer the option of reusing (sub-) routes. Imagine the following scenario: You have customers, suppliers and products. All have their endpoints and all offer the ability to store and retrieve documents:

* /api/customer/{customer_id}/document/{id}
* /api/supplier/{supplier_id}/document/{id}
* /api/product/{product_id}/document/{id}

In your internal functions, you will implement the logic for saving and retrieving documents generically and therefore only once. Something like: save_document(owner_type, owner_id, document). It makes no sense to create 3 different tables for documents in a database and in a NoSQL database it also makes little sense to create 3 different sub-schemas for documents. Right? And it is just as unnecessary to implement the function 3 times in an API. Even if 95 % of it is just copy&pase boilerplate code. The following example shows how you can define the sub-route for “documents” once and then reuse it several times. We implement the following 9 endpoints:

* GET /api/customer/{customer_id}/document
* POST /api/customer/{customer_id}/document
* GET /api/customer/{customer_id}/document/{id}
* GET /api/supplier/{customer_id}/document
* POST /api/supplier/{customer_id}/document
* GET /api/supplier/{customer_id}/document/{id}
* GET /api/product/{customer_id}/document
* POST /api/product/{customer_id}/document
* GET /api/product/{customer_id}/document/{id}

Of course, it would probably still need PUT and DELETE, so we will take the liberty of leaving them out here. That's our code for this 9 endpoints:

```python
import papys.core as papys
import papys.server as dev_server
from papys.route import PRoute as R
from papys.actions.core import PAction as A
from papys.actions.statics import StaticJsonAction as JsonA
from papys.http_methods import GET, POST


json_schema = {
    "type": "object",
    "properties": {
        "message": {"type": "string"},
        "number": {"type": "integer"},
    },
    "required": ["message"],
}

doc_route = R("/document") >> [
    (
        GET,
        JsonA(
            "Read Documents", {"message": "GET /document: Not implemented!"}
        ),  # >> Add more steps ...
    ),
    (
        POST,
        JsonA(
            "Save Document", {"message": "POST /document: Not implemented!"}
        ),  # >> Add more steps ...
    ),
] | R("/{doc_id}") >> [
    (
        GET,
        JsonA(
            "Read Document", {"message": "GET /document/{doc_id}: Not implemented!"}
        ),  # >> Add more steps ...
    )
]

customer_route = R("/customer/{customer_id}") | doc_route
supplier_route = R("/supplier/{supplier_id}") | doc_route
product_route = R("/product/{product_id}") | doc_route

api_route = R("/api") | customer_route | supplier_route | product_route

papys.add_route(api_route)

dev_server.run()
```
You recognize: We have only defined the endpoints for the documents once. We then added these defined routes for the documents to the endpoints of "customer", "supplier" and "products". Last but not least, we added them to the "api" route. This makes it easy to reuse defined routes.
\
\
Let's get back to the generic implementation of “document”. You remember: save_document(owner_type, owner_id, document). How does the POST action know what the owner_type and owner_id are? This is different in the path. In the case of GET /api/customer/{customer_id}/document/{doc_id}, the owner_type is = “customer” and the “owner_id” = {customer_id}. In the other examples, as already mentioned, it is different. This is where the hooks come into play.

## Hooks
Hooks refer to a route and apply accordingly to all actions of this route. Important: Hooks also apply to all sub-routes. Hooks are always executed before the action. The signature is almost identical to an action. They receive the request and response as parameters and return the true/false, status and request and response as a tuple. True means that the action process continues as normal. If false, the process is aborted and the response is sent to the client. Hooks can therefore be used to easily solve tasks centrally. Let's take a look at our example with the document path. We need a function that performs a mapping. There is a standard hook for this, ParaMapHook. You can pass a mapping of the path variables to this hook. You can overwrite values of path variables, assign existing values to new variable names or assign new values to a variable as a string. We need an ID and a type for our document path. The following code example shows how easy it is to implement such a mapping with a hook:

```python
import papys.core as papys
import papys.server as dev_server
from papys.route import PRoute as R
from papys.actions.core import PAction as A
from papys.http_methods import GET
from papys.hooks import ParaMapHook


def variable_test(req, resp):
    resp.to_convert = {
        "objectId": req.path_variables.get("id_for_doc", ""),
        "objectType": req.path_variables.get("type_for_doc", ""),
    }
    return 200, req, resp


path_variable_map = {"id_for_doc": "{customer_id}", "type_for_doc": "customer"}

doc_route = R("/document") >> [(GET, A("Variable-Test", variable_test))]

route = R("/customer/{customer_id}", ParaMapHook(path_variable_map)) | doc_route

papys.add_route(route)

dev_server.run()
```
We can therefore define a hook in the parent route, /customer/{customer_id}, which writes the relevant information to the path variables. The logic of the sub-route can now only ever query the two fixed values: "id_for_doc" and "type_for_doc". The logic of the sub-route does not need to know where exactly in the path it has been called and what the path variables are called. This means that the "documents" sub-route can be implemented generically in conjunction with a mapping hook and reused as required.
\
\
You need more than one hook for a path? Now worry you can chain them also: Hook1 >> Hook2

### Initialize and finalize hooks
We can define hooks not only for routes. We also have the option of defining a hook at the very beginning and at the very end. At the very beginning means before a route is called. We even have the option of changing the path. And at the very end means after the route has been completed. This is where we can decide on central final checks and clean-up work. Here is a concrete example. We also take the opportunity to show how a hook, analogous to an action, can be implemented both as a function and as a separate class. And while we're at it, functions can of course also be written in lambda syntax. Of course, these hooks can also be combined to use several if required: Hook1 >> Hook2:

```python
import papys.core as papys
import papys.server as dev_server
from papys.route import PRoute as R
from papys.actions.core import PAction as A
from papys.hooks import PHook, FunctionHook
from papys.request_response import Request, Response
from papys.http_methods import GET


route = R("/hook") >> [(GET, A("Do nothing", lambda req, resp: (200, req, resp)))]

papys.add_route(route)


class InitializeHook(PHook):
    def __init__(self):
        super().__init__()

    def process_hook(
        self, req: Request, resp: Response
    ) -> papys.Tuple[bool, int, Request, Response]:
        resp.to_convert = {"message": "Init-Hook"}
        # req.path = "/some-path" -> Only here (init hook) you can change the path.
        # return False, 200, req, resp -> Would cancel the process.
        return True, 200, req, resp


def finalize(req, resp: Response):
    resp.to_convert["message2"] = "Finalize-Hook"
    # True or False doesn't matter here.
    # Only the status code and the response are relevant.
    # You can still change all the properties of the response here.
    # resp.reset_content() -> This could, for example, ensure that no content is sent to the client.
    return True, resp.status_code, req, resp


# Set hook via a own class:
papys.set_initialize_hook(InitializeHook())

# Set hook via a function:
papys.set_finalize_hook(FunctionHook(finalize))


dev_server.run()
```

## Request object
The Request class contains all available information from the client's request and additionally generated information. You receive the current object of Request as a parameter of each function of an action or a hook. You can make changes to it and must return it as a return value at the end.
```python
def compatible_function(req: Request, resp) -> Tuple[int, Request, Response]:
    return 200, req, resp
```

You will find details on individual information and methods of this central class in separate chapters of this documentation.
                          
## Response object
The Response class is the brother of Request and contains all the information that is sent back to the client at the end. You receive the current object of Response as a parameter of each function of an action or a hook. You can make changes to it and must return it as a return value at the end.
```python
def compatible_function(req, resp: Response) -> Tuple[int, Request, Response]:
    return 200, req, resp
```

You will find details on individual information and methods of this central class in separate chapters of this documentation.
## Path cache
The resolution of the path to the correct graph is stored in an internal cache. This means that this calculation does not have to be repeated every time an identical path is called up. It is important to understand that only the graph itself is cached. The result itself is not saved and must be recalculated each time. It is therefore really only a matter of speeding up the evaluation of the path with its variables. You have the option of configuring how many paths are to be cached. The default is 100,000, but you can also implement and use a completely separate cache if you have a better mechanism. Use set_path_cache to set an own implementation or to use de default one with an other number of max path to store:
```python
import papys.core as papys
papys.set_path_cache(PathCache(100))
```

## Logger 
There is an integrated logger. This is included with every request as a reference. Request.logger. This logger logs structured in JSON format on the console. You have the option of implementing your own logger. You can assign this as follows:
```python
import papys.core as papys
papys.set_logger(yourLogger)
```
This is then also always made available in the request. Make sure you have all method implemented from papys.utils.PLogger.
\
\
Why does the standard logger only log to the console? Papys was developed with cloud native in mind. Hyperscalers such as AWS or Google offer out-of-the-box mechanisms with CloudWatch or Cloud Logging to transfer the console's output to a central log repository. Especially in the environment of serverless applications, it is not expedient to manage log files "locally". It was therefore decided not to implement a logger that manages its own log files.
\
\
You can use the integrated logger, or your own if it has been configured, directly from the request in your own functions or methods of classes. Here is an example:
```python
from papys.request_response import Request


def log_demo(req: Request, resp):
    req.logger.log_error("Your error message.", "your stack here ...", 1, req)
    return 200, req, resp
```
The logNo parameter is only a reference number for you and is optional. If you assign it uniquely in the code, you will know directly from where in the code the log entry originates based on this number. If you pass Request as an optional parameter, the process number is also logged. This allows you to assign different log entries to the same client call (request).
