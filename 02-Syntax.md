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
\
```python
Tbd.
```

## Reusability
## Hooks
## Request object
## Response object
## Path cache
## Logger 
