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

### Authorization

## Client Credential Flow (machine to machine)
Coming soon.

### Introduction

### Prerequisites

### Authentication

### Authorization
