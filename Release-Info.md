# Release information
## 0.6.0 - 2024/08/28
* New decorator for action function/method, papys_action.

## 0.5.0 - 2024/07/09
* New simple ApiKey mechanism to use a simple ApiKey authentication and authorization for internal usage.

## 0.4.0 - 2024/07/07
* Authorization: Client Credential Flow (M2M) for Keycloak adapter.
* New KcAcfCcfSwitchHook. Allows to combine Authorization Code Flow and Client Credential Flow for one route.
* New authorization_header property and method get_bearer_token of Request class.

## 0.3.0 - 2024/07/02
* New hook to enable fine-grained authorization for users authenticated with Keycloak OIDC. For specific groups.
* Many minor improvements and enhancements.

## 0.2.0 - 2024/06/21
* Improvement of the JSON validators so that the completely error message is no longer automatically returned. New parameter of the classes: JsonReqValidatorAction and JsonRespValidatorAction: return_full_error. Default is False.
* Add new functionalities to handle cookies in an easy way. New methods to Response class for adding and removing cookies.
* The global configuration is now available in the Request object: global_config attribute.
* A new Keycloak OIDC support is available as beta. With this functions it's very easy to protect route(s) using a Keycloak IAM.
* The error handling now logs also the stacktrace for more details.


