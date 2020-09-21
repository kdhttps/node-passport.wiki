In this blog, we will secure our Nodejs application with the Gluu OpenID Connect(OIDC) Authorization Code flow and SSO.

# What and Why OpenID Connect OAuth 2.0 security?

It is the security framework. It has many flows as per application requirements, that defines how to request and respond for authentication and authorization.

There are many reasons why to choose it,

1. `Security`

    The user identity and data security is a crucial part of every application. Your application should need to be 100% sure that the one who is using the application is the correct user. The only username/password security to identify users and for application security is a bad idea :-1:.

2. `SSO(Single Sign-On)`

    Just guess you have many applications/products and you are prompting the login page to user to access every individual application. This is bad. The solution is SSO. The OpenID Connect OAuth 2.0 is by default provide this great feature. In SSO, the user just needs to log in once, and then the user will be able to access Your any applications.

3. Share Identity of user with other application

    This is also one of the best features of OpenID Connect OAuth 2.0. 

    For example: You have one multiple player game application and you are prompting registration form, force users to enter details, and login users to play games. isn't it a bad idea? The solution is OpenID Connect OAuth 2.0.
    
    You must have seen in so many applications that log in with Twitter, Gmail, Facebook, etc.... So Once a user clicks on a button it redirects us to specific social media(OP - OpenID Connect Server). Users login to social media, redirect back to the current application and the current application allows us to log in. So How can social media platform allows the other application to authenticate and authorized user so This is OpenID Connect OAuth 2.0 security.

4. Many other features

   It provides an awesome feature to control user authentication using OAuth Tokens. For example: Allow users to use applications for specific time limits using access token expiration, revoke tokens and get a new token using the refresh token to continue user session.  

Now think if you are building this thing on your own then this is also not a good idea Instead of use OpenID Connect Provider. In the market, one of the best OpenID Connect providers is [Gluu](HTTP://gluu.org) who passed OpenID Connect Certification many times and the best thing about it is Open Source :heart:.

Let's secure Nodejs application using Gluu OpenID Connect OAuth 2.0 and achieve the Single Sign On(SSO) facility.

# Terminology

### 1.OpenID Connect Server/Provider

It is the server that follows the OpenID Connect standard and provides all the OpenID Connect features. **For Example:**: In your multiplayer game application, you are using **Google** for user login and authentication then **Google** is your OpenID Connect Server. 

Abbreviations for OpenID Connect Server/Provider:

- OP Server: OpenID Connect Provider Server
- OIDC Server: OpenID Connect Server
- OIDC Provider: OpenID Connect Provider

All are the same :sunglasses:.

### 2.RP (Relying Party)

It is your application that uses OIDC Server for user authentication **For Example:** In your multiplayer game application, you are using **Google** for user login and authentication then **Google** is your OpenID Connect Server and **multiplayer game application** is RP(Relying Party). In OpenID Connect it called as **RP**. You can use **SP(Service Provider)** abbreviations also.

# Prerequisite

1. Node JS >= v12.x.x
2. NPM >= v6.x.x
3. Clone or download node-passport for quick SP configuration. You can make your own also.
4. [Gluu Server](https://gluu.org/docs/gluu-server/4.2/)

# Flow

In this flow, I am implementing the "OpenID Connect Authorization Code Flow" security. It is a widely used flow for Web Application Security.

