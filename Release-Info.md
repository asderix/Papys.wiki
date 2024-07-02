# Release information
## 0.4.0 - Coming soon
* Authorization: Client credential flow (M2M) for Keycloak adapter.
* Include FunctionHook into PHook. Analog PAction.

## 0.3.0 - 2024/07/02
* New hook to enable fine-grained authorization for users authenticated with Keycloak OIDC. For specific groups.
* Many minor improvements and enhancements.

## 0.2.0 - 2024/06/21
* Improvement of the JSON validators so that the completely error message is no longer automatically returned. New parameter of the classes: JsonReqValidatorAction and JsonRespValidatorAction: return_full_error. Default is False.
* Add new functionalities to handle cookies in an easy way. New methods to Response class for adding and removing cookies.
* The global configuration is now available in the Request object: global_config attribute.
* A new Keycloak OIDC support is available as beta. With this functions it's very easy to protect route(s) using a Keycloak IAM. Just add this code to your app:
```python
with KcOIDCFactory() as oidc:
        oidc.server_host = "https://host-of-papys-rest-api.com"        
        oidc.auth_url = "https://host-of-keycloak.com/auth/realms/"
        oidc.client_id = "client-id"
        oidc.client_secret = "the-secret-from-keycloak"
        oidc.realm = "your-realm"
        oidc.app_redirect_url = "http://example.com/where-your-app-is"

oidc_guard = oidc.get_route_guard_hook()

# Use the guard in your route to protect:
protected_route = R("/protected", oidc_guard) >> [
    (GET, YourActionHere("My action"))
]
```

That's it.
* The error handling now logs also the stacktrace for more details.


