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
There are various use cases in which it is sufficient for a user to be authenticated. However, there are of course also use cases in which differentiated authorizations must be assigned to a user. The two classic groups are administrators and normal users. In Keycloak, you can simply create groups and assign users to groups. Papys provides a hook for integration into routes. This allows you to easily control access to routes and methods for groups. The functionality is very simple. You define whether the authorization is "allowing" or "blocking". If the authorization is permissive, only users who are in a defined group have access, the others do not. If the authorization is blocking, all users have access except those who are in one of the defined groups. As a rule, you will probably define "allowing" authorizations. You can then define a list of groups for each http method (GET, POST, PUT, DELETE). You can then simply link this defined hook with an authentication hook and use it for the route. Sounds more complicated than it is. A concrete example shows how easy it is:

```python
import papys.core as papys
import papys.server as dev_server
from papys.route import PRoute as R
from papys.actions.core import PAction as A
from papys.actions.statics import StaticJsonAction as JsonA
from papys.http_methods import GET
from papys.security import KcOidcAcfFactory
from papys.request_response import Request, Response
from papys.security_hooks import UserInfoAuthorizationHook


with KcOidcAcfFactory() as oidc:
    oidc.server_host = "http://localhost:8000"
    oidc.auth_url = "https://your-keycloak-host.com/auth/realms/"
    oidc.client_id = "your-client-id"
    oidc.client_secret = "your-long-secret"
    oidc.realm = "your-realm"
    oidc.app_redirect_url = "http://localhost:8000/protected"

oidc_guard = oidc.get_route_guard_hook()

auth_hook = UserInfoAuthorizationHook()
auth_hook.type = "allow"
auth_hook.GET_groups = {"/normal-users"}

oidc_guard >> auth_hook

# Test with a user which is not member of the group "normal-users":
protected_route = R("/protected", oidc.get_route_guard_hook()) >> [
    (GET, JsonA("Protected Route", {"message": "Every authenticated user has access"}))
]

# Test with a user which is a member of the group "normal-users":
auth_route = R("/auth", oidc_guard) >> [
    (GET, JsonA("Authenticated Route", {"message": "Only authorized users has access"}))
]

# Test with no authentication:
unprotected_route = R("/unprotected") >> [
    (GET, JsonA("Unprocted Route", {"message": "Everyboy has access"}))
]

papys.add_route(protected_route)
papys.add_route(auth_route)
papys.add_route(unprotected_route)


def test_app(env, func):
    return papys.app(env, func)


dev_server.run(test_app)

```

**Important**: Two requirements must be met for it to work:
1. You must have parameterized in Keycloak that user groups are included in the user info. This is not the case by default.
2. You must name the groups exactly as they are displayed in the Keycloak user info.
\
The group setting in Keycloak to display the user groups in the user info is done via custom mapping. The following illustration shows how you can make the settings:

![Image](https://papys.asderix.com/img/Papys_Doku-OIDC-Flows-Auth-Flow-kcUserGorupMapping.png)

1. Go to Clients an there to the tab "Client scopes". Click to the first scope, starting with your realm name and ending with "-dedicated". Choose "Add mapper" and the option "By configuration" on the next screen.
2. Choose "Group Membership".
3. Set the "Token Claim Name" to "roles". This is the default value. You can configure the name of the attribute with: auth_hook.user_info_group_attribute_name = "roles-attribute-name" if you wish an other attribute name here.
4. Make sure the option "Add to userinfo" is set to "On".

Finally, you will find an example code sniped with all configuration options below:

```python

auth_hook = UserInfoAuthorizationHook()
auth_hook.type = "allow"
# auth_hook.type = "deny"
auth_hook.GET_groups = {"/read-users", "other-group"}
auth_hook.POST_groups = {"/new-write-users"}
auth_hook.PUT_groups = {"/update-write-users"}
auth_hook.DELETE_groups = {"/delete-write-users"}
auth_hook.user_info_group_attribute_name = "roles"
# If true, a attribute with the 'sub' value is added to the request body
auth_hook.add_user_sub_to_body = True
# If auth_hook.add_user_sub_to_body is True, this is the attribute name. Default: user_id
auth_hook.user_id_body_attribute_name = "id"
```

## Client Credential Flow (machine to machine)
### Introduction
The Client Credential Flow (CCF) is very different from the Authentication Code Flow (ACF). The use of the CCF is based on the assumption that the client server is located in a secure environment and is informed of the necessary access information via secure channels. While in the ACF a user logs in via an application, which is called "client" in the OAuth context (don't let this confuse you, as a browser is sometimes also called a client in the ACF), in the CCF this "client" logs in directly. In the context of Keycloak, it should be mentioned at this point that Keycloak also creates a user for the CCF for the client. However, this is a purely technical type of implementation. In the OAuth sense, the client logs into the CCF and not a user. We will come back to this aspect briefly in the chapter on authorization. The simplified procedure is as follows: The client server sends the IdP (keycloak) a token request. To do this, it sends it the client-id and secret. The IdP then issues a token (JWT). This contains at least the access token. The client server now uses this access token (bearer token) to send requests to the actual backend (Papys application). This checks the validity of this token via IdP and responds to the client server. This token validation could also take place offline without a request to the IdP by validating the signature of the JWT with the public key used. This has advantages but also two major disadvantages, which is why Papys performs the validation with a request to Keycloak. The two disadvantages are: 1) The public key must be downloaded from Keycloak and made available to Papys. 2) and more importantly, a token can be revoked in Keycloak. This cannot be detected during an offline check and the token is valid for as long as the validity period in the token defines. It is important that the client server knows the authentication endpoint from the IdP itself. Papys does not provide this for security reasons. The process described can be represented graphically in a simplified form as follows:

![Image](https://papys.asderix.com/img/Papys_Doku-OIDC-Flows-ClientCredential-Flow.png)

### Prerequisites
You need an installed Keycloak realm and a client.

### Authentication and authorization
Authentication and Authorization are basically set up in the same way as in the Authorization Code Flow. That is why we are combining the two here. You define the corresponding configurations with the factory and then receive a hook that you can use in the desired routes. If you also need authorization in addition to authentication, you can configure this in the same way as the Authorization Code Flow with the AuthorizationHook and link this hook to the AuthorizationHook. The following code example shows these options:

```python
import papys.core as papys
import papys.server as dev_server
from papys.route import PRoute as R
from papys.actions.core import PAction as A
from papys.actions.statics import StaticJsonAction as JsonA
from papys.http_methods import GET
from papys.security import KcOidcCcfFactory
from papys.security_hooks import UserInfoAuthorizationHook


with KcOidcCcfFactory() as oidc:
    oidc.auth_url = "https://lemur-8.cloud-iam.com/auth/realms/"
    oidc.realm = "your-realm"
    oidc.client_id = "your-client-id"
    oidc.client_secret = "your-client-secret"

oidc_guard = oidc.get_route_guard_hook()

auth_hook = KcOidcAcfAuthorizationHook()
auth_hook.type = "allow"
auth_hook.GET_groups = {"/read-users", "/backoffice-users"}

oidc_guard >> auth_hook

# Test with a client which is not member of the group "/backoffice-users" oder "/read-users":
protected_route = R("/protected", oidc.get_route_guard_hook()) >> [
    (GET, JsonA("Protected Route", {"message": "Every authenticated user has access"}))
]

# Test with a client which is a member of the group "/backoffice-users" or not:
auth_route = R("/auth", oidc_guard) >> [
    (GET, JsonA("Authenticated Route", {"message": "Only authorized users has access"}))
]

# Test with no authentication:
unprotected_route = R("/unprotected") >> [
    (GET, JsonA("Unprocted Route", {"message": "Everyboy has access"}))
]

papys.add_route(protected_route)
papys.add_route(auth_route)
papys.add_route(unprotected_route)


def test_app(env, func):
    return papys.app(env, func)


dev_server.run(test_app)

```
To test the example above, you must first obtain a token directly from Keycloak and then send the access token in the Authorization header as a bearer token. You can do this with cURL as follows:

```bash
curl --location 'https://{your-keycloak-host.com}/auth/realms/{your-realm-name}/protocol/openid-connect/token' \
--header 'Content-Type: application/x-www-form-urlencoded' \
--data-urlencode 'client_id={your-client-id}' \
--data-urlencode 'client_secret={your-client-secret}' \
--data-urlencode 'grant_type=client_credentials'
```
This returns you something like this:
```json
{
    "access_token": "the-access-token...",
    "expires_in": 300,
    "refresh_expires_in": 0,
    "token_type": "Bearer",
    "not-before-policy": 0,
    "scope": "profile email"
}
```

Not all values have to be identical, this depends on the settings in Keycloak. The "access_token" attribute is important. You can now use this to make the call to the Papys backend:

```bash
curl --location 'http://localhost:8000/auth' \
--header 'Authorization: Bearer the-access-token...'
```

For this example to work, it is necessary that Keycloak is configured correctly. The following overview shows the necessary configuration:

![Image](https://papys.asderix.com/img/Papys_Doku-OIDC-Flows-CCF-KcConfig.png)

Explanations:
1. In the client detail configuration, go to the "Settings" tab and scroll to the "Capability Config" section. Make sure that the option "Service account roles" is activated. This will activate the client credential flow in Keycloak.The following settings (2-4) are only necessary if you need authorization in addition to authentication.
2.Make sure that the "Add to token introspection" option is activated in the mapping so that the group information is included in the token validation response. You can find instructions on how to access this screen in the Authentication Code Flow documentation.
3. I mentioned at the beginning that Keycloak also technically creates a user for the client in the case of the client credentials flow. Here we are again. To assign a group to a client in the same way as for a user, you need to click on the link at the top of the "Service account roles" tab. This is called "service-account-your_client_id". This link takes you to the user mask.
4. Go to the "Groups" tab to assign the desired groups to the user associated with the client.

## Mixed usage
There are use cases for APIs in which you want to offer both authentication methods. Please note the technical differences between Authorization Code Flow and Client Credential Flow. In the second case, you have an application as a registered entity, in the first case a specific user. Not all use cases are suitable for offering both methods at the same time. There are certainly more use cases in which there are endpoints only for ACF and endpoints only for CCF (e.g. for automated tasks). In such cases, you can simply use a different hook for each route. If you want to support both methods simultaneously for a route, you can combine the two hooks of ACF and CCF using the KcAcfCcfSwitchHook. Pay attention to the configuration of the groups in Keycloak for the users and clients if you then want to supplement this hook with an authorization hook. These must match. It is important to recognize that the user info is different for the two procedures. If you access the user info from the request in the mixed procedure, you must therefore know which procedure was used to authenticate the user/client. For this purpose, the KcAcfCcfSwitchHook set the request property "authentication_method". Authentication Code Flow results in the entry "KcAccf" and Client Credential Flow results in the entry "KcCcf". Based on this information, you know which object you receive in the user_info property. Here is a concrete example with a KcAcfCcfSwitchHook for a route using both methods.

```python
import papys.core as papys
import papys.server as dev_server
from papys.route import PRoute as R
from papys.actions.core import PAction as A
from papys.actions.statics import StaticJsonAction as JsonA
from papys.http_methods import GET
from papys.security import KcOidcCcfFactory, KcOidcAcfFactory
from papys.security_hooks import KcAcfCcfSwitchHook

with KcOidcAcfFactory() as acf:
    acf.server_host = "http://localhost:8000"
    acf.auth_url = "https://your-keycloak-host.com/auth/realms/"
    acf.client_id = "your-client-id"
    acf.client_secret = "your-client-secret"
    acf.realm = "your-realm-name"
    acf.app_redirect_url = "http://localhost:8000/acf"
    acf.redirect_to_login = True

acf_guard = acf.get_route_guard_hook()

with KcOidcCcfFactory() as ccf:
    ccf.auth_url = "https://lemur-8.cloud-iam.com/auth/realms/"
    ccf.realm = "your-realm-name"
    ccf.client_id = "your-client-id"
    ccf.client_secret = "your-client-secret"

ccf_guard = ccf.get_route_guard_hook()

mixed_guard = KcAcfCcfSwitchHook(acfHook=acf_guard, ccfHook=ccf_guard)


# Test with a user via Authentication Code Flow:
acf_route = R("/acf", acf_guard) >> [
    (
        GET,
        JsonA(
            "Authorization Code Flow Protected", {"message": "User is authenticated."}
        ),
    )
]

# Test with a client via Client Code Flow:
ccf_route = R("/ccf", ccf_guard) >> [
    (GET, JsonA("Client Code Flow Protected", {"message": "Client is authenticated."}))
]

# Test with a user (ACF) and a client (CCF):
mixed_route = R("/mixed", mixed_guard) >> [
    (
        GET,
        JsonA("Mixed Protected Route", {"message": "User or Client is authenticated."}),
    )
]

papys.add_route(acf_route)
papys.add_route(ccf_route)
papys.add_route(mixed_route)


def test_app(env, func):
    return papys.app(env, func)


dev_server.run(test_app)

```
# A simple ApiKey-Authorization
In order to implement a zero trust approach in an internal network, it is sometimes sufficient for a client to be authenticated using an ApiKey. The ApiKey must be securely exchanged and stored. Papys provides a simple way to protect the application or individual routes using an ApiKey. Only use this approach in protected environments. The mechanics are the same as for the OICD Keycloak adapter. You use the factory to create the configuration and then receive a hook that you can use for the required routes. As with the Keycloak adapters, you can also add an authorization hook to this hook, which enables a role-based authorization check. Here is an example with the standard configuration:

```python
import papys.core as papys
import papys.server as dev_server
from papys.route import PRoute as R
from papys.actions.core import PAction as A
from papys.actions.statics import StaticJsonAction as JsonA
from papys.http_methods import GET
from papys.security import ApiKeyAuthentificationFactory, ApiKey
from papys.security_hooks import UserInfoAuthorizationHook


with ApiKeyAuthentificationFactory() as apikey:
    apikey.add_key(
        ApiKey(
            key="GrphiE5A0lmB4Ap68OwuprPDhovOYVYUTIGx52EBT3LGI5UWR1waLIwvmT9lDrzMAmy",
            groups=["/admin"],
        )
    )
    apikey.add_key(
        ApiKey(
            key="NoGrphiE5A0lmB4Ap68OwuprPDhovOYVYUTIGx52EBT3LGI5UWR1waLIwvmT9lDrzMA"
        )
    )

apikey_guard = apikey.get_route_guard_hook()

auth_hook = UserInfoAuthorizationHook()
auth_hook.GET_groups = {"/admin"}

apikey_guard >> auth_hook

# Test with query parameter without groups
# Test with authentication header without groups
route1 = R("/api-key-only", apikey.get_route_guard_hook()) >> [
    (
        GET,
        JsonA("ApiKey protected", {"message": "Client is authenticated."}),
    )
]

# Test with query parameter with groups
# Test with authentication header with groups
route2 = R("/api-key-groups", apikey_guard) >> [
    (
        GET,
        JsonA(
            "ApiKey protected with authorization",
            {"message": "Client is authenticated and authorized."},
        ),
    )
]

papys.add_route(route1)
papys.add_route(route2)


def test_app(env, func):
    return papys.app(env, func)


dev_server.run(test_app)

```

You can transmit the ApiKey in two ways: Query parameter or http header. The default values are:
- Query parameter: apiKey. E.g. ?apiKey=abcd
- http header: Authorization. E.g. Authorization abcd

Of course, you have the configuration option to parameterize these and other values. Here is a code excerpt with the complete configuration options:

```python
with ApiKeyAuthentificationFactory() as apikey:
    apikey.api_key_header_name = "Authorization" #Header
    apikey.api_key_qp_name = "myApiKey" # Query-Parameter
    apikey.user_info_group_attribute_name = "groups" # Name of the role attribut in user_info. Default: roles
    apikey.add_key(
        ApiKey(
            key="GrphiE5A0lmB4Ap68OwuprPDhovOYVYUTIGx52EBT3LGI5UWR1waLIwvmT9lDrzMAmy",
            groups=["/admin"],
        )
    )
    apikey.add_key(
        ApiKey(
            key="NoGrphiE5A0lmB4Ap68OwuprPDhovOYVYUTIGx52EBT3LGI5UWR1waLIwvmT9lDrzMA"
        )
    )
```

This option also allows you to access the user_info object of Request. It contains the two attributes: api_key with the ApiKey and "roles" with the groups. The specific name of the second attribute depends on your settings. The default is "roles".
