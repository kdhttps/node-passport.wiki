In this blog, I'll describe you that how you can integrated `OpenID Connect OAuth 2.0 Single Sign On` feature into your `NodeJS Application` using the `Gluu OpenID Connect Server/Provider`.

In this blog, I am securing `NodeJS Application` using `OpenID Connect Authorization Code security flow`. For quick integration and configuration I am using NPM package `passport` and `passport-openidconnect`. If you are using any other programing language or platform then you can definitely find the `OAuth library` for your platform, just search it on google, find it and try to implement it.

[Please check my previous blog to get more idea on OpenID Connect OAuth 2.0 concepts and flows](https://github.com/kdhttps/node-passport/wiki/OpenID-Connect-OAuth-2.0-Overview-and-Security-Flows).

## OIDC Authorization Code Flow

It is a widely used flow for Web Application Security. Where you no need to expose `access_token` in the browser.

![OpenID Connect Authorization Code Flow](https://user-images.githubusercontent.com/39133739/93778662-c2d57980-fc43-11ea-9b6b-d6922136f095.png)

```
https://sequencediagram.org

title OIDC Authorization Code Flow

actor "++**User**++" as User #yellow
fontawesome5solid f2d0 "++**RP**++" as RP #purple
fontawesome5solid f5fd "++**Gluu OIDC Server**++" as OIDC #green

User->RP: login request or directly request for protected resources \nusing browser or mobile app
RP->OIDC: Redirect to **you_op_server.com/authorize** endpoint with \n **repsonse_type=code**, **redirect_uri**, **state** and some more as per requirements
note over OIDC#lightgreen: Auth Process Started \ne.g. Login page or 2FA
note over OIDC#lightgreen: User enter credentials
note over OIDC#lightgreen: OIDC Server Authenticate the user and \nif all is ok then redirect to RP with **code** and **state
OIDC->RP: Redirected to RP **your_rp.com/redirect_uri?code=[string]&state=[string]**
RP->OIDC: Request to **your_op_server.com/token** endpoint with **code**
OIDC->RP: Return **access_token**
RP->OIDC: Request to **your_op_server.com/userinfo** endpoint with **access_token** 
OIDC->RP: Return user details
RP->RP: Verify user and allow
RP->User: Allow login or allow to access protected endpoints(resources)
```

# Prerequisite

1. Node JS >= v12.x.x
1. NPM >= v6.x.x
1. Clone or download [node-passport](https://github.com/kdhttps/node-passport) for quick SP configuration. You can make your own also.
1. [Gluu CE with Shibboleth SAML IDP](https://gluu.org/docs/gluu-server) >= 4.x.x, during Gluu CE installation it will ask you `Install Shibboleth SAML IDP` and you need to install SAML IDP into your Gluu CE. [Check here for more details about Gluu Server](https://gluu.org/docs/gluu-server)

## Implementation and integration

### Stage 1 RP Configuration: Generate Authorization URL and Request to OP Server

The `NodeJS` is acting here as a RP(Relying Party) and `Gluu` as a OP Server Provider.

- You can manually generate this URL and send redirect GET request to OP Server. [Check details here for manual integration](). But we are using `passport` and `passport-openidconnect` then we just need to add configuration and all this things handle by passport library.


