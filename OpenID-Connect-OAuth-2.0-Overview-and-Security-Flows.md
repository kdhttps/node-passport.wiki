In this blog, I'll give you an overview of OpenID Connect and its security flows.

## What and Why OpenID Connect OAuth 2.0 security?

It is the security framework. It has many flows as per application requirements, that defines how to request and respond for authentication and authorization.

There are many reasons why to choose it,

1. `Security` :closed_lock_with_key: 

    The user identity and data security is a crucial part of every application. Your application should need to be 100% sure that the one who is using the application is the correct user. The only username/password security to identify users and for application security is a bad idea :-1:.

2. `SSO(Single Sign-On)` :100: 

    Just guess you have many applications/products and you are prompting the login page to user to access every individual application. This is bad. The solution is SSO. The OpenID Connect OAuth 2.0 is by default provide this great feature. In SSO, the user just needs to log in once, and then the user will be able to access Your any applications.

3. Share User info with other application :dart: 

    This is also one of the best features of OpenID Connect OAuth 2.0. 

    **For example:** You have one **multiple player game application** and you are prompting registration form, force users to enter details, and login users to play games. isn't it a bad idea? **The solution is OpenID Connect OAuth 2.0.**
    
    You must have seen in so many applications that log in with **Twitter, Gmail, Facebook,** etc.... So Once a user clicks on a button it redirects us to specific social media(OP - OpenID Connect Server). Users login to social media, redirect back to the current application and the current application allows us to log in. **So How can social media platform allows the other application to authenticate and authorized user so This is OpenID Connect OAuth 2.0 security.**

4. Many other features :bookmark_tabs: 

   It provides an awesome feature to control user authentication using **OAuth Tokens**. For example: Allow users to use applications for specific time limits using **access token expiration, revoke tokens**, and get a new token using the **refresh token** to continue user session.  

# [Gluu](https://gluu.org) :1st_place_medal: 

Now think if you are building these above features on your own then this is also not a good idea. Use OpenID Connect Provider. In the market, one of the best OpenID Connect providers is [Gluu](HTTP://gluu.org) who has passed OpenID Connect Certification many times, customization, and the best thing about it is Open Source :heart:.

## Terminology :books: 

### 1.OpenID Connect Server/Provider

It is the server that follows the OpenID Connect standard and provides all the OpenID Connect features. **For Example:**: In your multiplayer game application, you are using **Google** for user login and authentication then **Google** is your OpenID Connect Server. 

Abbreviations for OpenID Connect Server/Provider:

- OP Server: OpenID Connect Provider Server
- OIDC Server: OpenID Connect Server
- OIDC Provider: OpenID Connect Provider

All are the same :sunglasses:.

### 2.RP (Relying Party)

It is your application that uses OIDC Server for user authentication **For Example:** In your multiplayer game application, you are using **Google** for user login and authentication then **Google** is your OpenID Connect Server and **multiplayer game application** is RP(Relying Party). In OpenID Connect it called as **RP**. You can also call it **SP(Service Provider)** and **OP Client**.

# Flow

There are many flows in OpenID Connect.

## 1. Implicit Flow

Don't use it because it exposes `access_token` into the browser URL and you will not have a `refresh_token` facility because the OP client is not able to call the `/token` endpoint which requires client authentication.

Below is the implicit flow diagram which helps you to understand the whole flow.

![implicit flow](https://user-images.githubusercontent.com/39133739/93784833-0da6bf80-fc4b-11ea-912f-93ad9e74b164.png)

```
https://sequencediagram.org/

title Implicit Flow

actor "++**User**++" as User #yellow
fontawesome5solid f2d0 "++**RP**++" as RP #purple
fontawesome5solid f5fd "++**Gluu OIDC Server**++" as OIDC #green

User->RP: login request or directly request for protected resources \nusing browser or mobile app
RP->OIDC: Redirect to **you_op_server.com/authorize** endpoint with \n **repsonse_type=token** and **redirect_uri**
note over OIDC#lightgreen: Auth Process Started \ne.g. Login page or 2FA
note over OIDC#lightgreen: User enter credentials
note over OIDC#lightgreen: OIDC Server Authenticate the user and \nif all is ok then redirect to RP with **access_token**
OIDC-#red>RP: Redirected to RP **your_rp.com/redirect_uri?access_token=[string]**. \nNote here **access_token** is in URL.
RP->OIDC: Request to **your_op_server.com/userinfo** endpoint with **access_token** 
OIDC->RP: Return user details
RP->RP: Verify user and allow
RP->User: Allow login or allow to access protected endpoints(resources)
```

## 2. Authorization Code Flow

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

Use it for your web application security. Let's see the programetically implementation.

### Stage 1 RP Configuration: Generate Authorization URL and Request to OP Server

- First you need generate `Authorization` request to OP Server to `authorization_endpoint`. 

- You can get the `authorization_endpoint` from `OP Discovery URL`. Hit `https://your_op_server.com/.well-known/openid-configuration` URL into your bowser. If your OP supports OpenID Connect concepts then you will definitely get response from this endpoint. In gluu case it is like `https://your_op_server.com/oxauth/restv1/authorize`.

- search `authorization_endpoint` in discovery response. 

- Now we need to build authorization request. as we are implementing the authorization code flow we need to pass below query parameters.

```url
https://your_op_server.com/oxauth/restv1/authorize
?response_type=code
&client_id=13d55391-c08f-467c-85db-6a4a4f3b7c8f
&redirect_uri=http://localhost:4200/auth/oidc/redirect
&scope=openid openid email profile
&state=T0jhEMilZoZhdp17aCQrN/aI
```