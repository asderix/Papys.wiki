# OAuth / OpenID Connect (OIDC) with Keycloak
Thanks to the OAuth standard (inclusiv the OIDC layer), authentication is basically simple, but sometimes still hard. It depends on the details and despite the standard, there are several options. On the one hand, the standard leaves room for decision-making and/or interpretation and on the other hand, there are aspects of the whole process that are not covered by the standard and depend on the specific solution. In any case, from my point of view, there are very important reasons why you need to implement authentication yourself these days. There are various established solutions that use the OAuth/OIDC standard and make it possible to outsource the authentication aspect and focus on the actual business logic. As a rule, authentication is not a unique selling point and you can only fourth if it is insecure. Keycloak is a widely used open source software for authentication. Originally developed by Red Hat, it is now owned by the Linux Foundation and is being further developed as part of the Cloud Native Computing Project. You can operate it yourself or obtain it from specialized companies as SaaS. More information can be found here: [https://www.keycloak.org/](https://www.keycloak.org). Papys offers an out-of-the-box integration of Keycloak, which makes it very easy to protect a Papys application with Keycloak.
\
\
For the examples in this documentation, I have used a Keycloak as SaaS from [https://www.cloud-iam.com/](https://www.cloud-iam.com/). There are no connections to [https://www.cloud-iam.com/](https://www.cloud-iam.com/) and it is not a recommendation to use the service productively. However, the free version for developers could be interesting to quickly evaluate the function of Papys. With [https://www.cloud-iam.com/](https://www.cloud-iam.com/) you have a working Keycloak instance within minutes.

## Authorization Code Flow (human)
### Introduction
In simple terms, a person identifies themselves to the IdP using the authorization code flow and hands over the token received to the service. The service in turn goes to the IdP with its credentials and verifies the token. The person usually needs a GUI to enter their credentials and it is recommended that the authentication is reinforced with a second factor.
\
\
Simplified flow diagram:
\
\
![OIDC-Flow](https://papys.asderix.com/img/Papys_Doku-OIDC-Flows-Auth-Flow.png)

### Prerequisites
You need an installed Keycloak realm, a client and at least one user (for testing).

### Authentication
With Papys, you can protect any route in two steps via Keycloak and the Authorization Code Flow. First you parameterize the Keycloak settings and then you set the hook you have received in the routes you want to protect. That is all.
\
\
Simple configuration example. Hint: Test it with the following URL (http://localhost:8000/login).
\
\
**Important**: Do not write the credentials directly into the source code of the program. Store them securely outside and make this information accessible to the program via configuration. In the following example codes, these credentials are written directly into the code for clarity.

```python
import papys.core as papys
import papys.server as dev_server
from papys.route import PRoute as R
from papys.actions.core import PAction as A
from papys.actions.statics import StaticJsonAction as JsonA
from papys.http_methods import GET
from papys.security import KcOidcAcfFactory


with KcOidcAcfFactory() as oidc:
    oidc.server_host = "http://localhost:8000"
    oidc.auth_url = "https://your-keycloak-host.com/auth/realms/"
    oidc.client_id = "your-client-id"
    oidc.client_secret = "your-long-secret"
    oidc.realm = "your-realm"
    oidc.app_redirect_url = "http://localhost:8000/protected"

oidc_guard = oidc.get_route_guard_hook()

protected_route = R("/protected", oidc_guard) >> [
    (GET, JsonA("Protected ressource", {"access": "granted!"}))
]

papys.add_route(protected_route)


def test_app(env, func):
    return papys.app(env, func)


dev_server.run(test_app)

```
\
The mapping of the settings to the information in Keycloak can be seen in the following illustration:
\
![KeycloakMapping](https://papys.asderix.com/img/Papys_Doku-OIDC-Flows-Auth-Flow-KcPropMapping.png)
\
You were told to test the example with the URL /login. Papys automatically creates three routes for the OIDC Flow:
- /login
- /logout
- /callback

You can also configure these default routes if you need others. In addition, you have the option to define whether Papys should automatically redirect to the login URL if a client is not logged in. This means that the client does not need to know the login path at all. Here is a complete example with all setting options:
\
```python
import papys.core as papys
import papys.server as dev_server
from papys.route import PRoute as R
from papys.actions.core import PAction as A
from papys.actions.statics import StaticJsonAction as JsonA
from papys.http_methods import GET
from papys.security import KcOidcAcfFactory


with KcOidcAcfFactory() as oidc:
    oidc.server_host = "http://localhost:8000"
    oidc.auth_url = "https://your-keycloak-host.com/auth/realms/"
    oidc.client_id = "your-client-id"
    oidc.client_secret = "your-long-secret"
    oidc.realm = "your-realm"
    oidc.app_redirect_url = "http://localhost:8000/protected"
    oidc.callback_path = "/call-me-back"
    oidc.login_path = "/log-me-in"
    oidc.logout_path = "/log-me-out"
    oidc.redirect_to_login = True

oidc_guard = oidc.get_route_guard_hook()

protected_route = R("/protected", oidc_guard) >> [
    (GET, JsonA("Protected ressource", {"access": "granted!"}))
]

papys.add_route(protected_route)


def test_app(env, func):
    return papys.app(env, func)


dev_server.run(test_app)
```
### User information
As soon as you protect a route with Papy's Keycloak implementation, you automatically have the Keycloak user information available in the request object. You can use this if you need to use the user ID or user name, etc.

```python
import papys.core as papys
import papys.server as dev_server
from papys.route import PRoute as R
from papys.actions.core import PAction as A
from papys.actions.statics import StaticJsonAction as JsonA
from papys.http_methods import GET
from papys.security import KcOidcAcfFactory
from papys.request_response import Request, Response


def use_user_info(req: Request, resp: Response):
    user_info = req.user_info
    resp.to_convert = {
        "userId": user_info.get("sub", "unknown"),
        "email": user_info.get("email", "unknown"),
    }
    return 200, req, resp


with KcOidcAcfFactory() as oidc:
    oidc.server_host = "http://localhost:8000"
    oidc.auth_url = "https://your-keycloak-host.com/auth/realms/"
    oidc.client_id = "your-client-id"
    oidc.client_secret = "your-long-secret"
    oidc.realm = "your-realm"
    oidc.app_redirect_url = "http://localhost:8000/protected"

oidc_guard = oidc.get_route_guard_hook()

protected_route = R("/protected", oidc_guard) >> [
    (GET, A("Show user info", use_user_info))
]

papys.add_route(protected_route)


def test_app(env, func):
    return papys.app(env, func)


dev_server.run(test_app)

```
\
**Important:** What attributes/information you have in the user_info property depends on your keycloak settings. You can use settings and your own mappings in Keycloak to define which information is returned in the user info endpoint.

### Authorization

## Client Credential Flow (machine to machine)
Coming soon.

### Introduction

### Prerequisites

### Authentication

### Authorization
