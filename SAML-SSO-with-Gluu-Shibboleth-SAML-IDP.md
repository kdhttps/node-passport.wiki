# SAML SSO

In this blog, I am going your about SAML flow, SAML configuration in Gluu CE(Shibboleth SAML IDP) and Configure your Node Application as a Service Provider(SP).

# Prerequisite

1. Node JS >= v12.x.x
2. NPM >= v6.x.x
3. [Gluu CE with Shibboleth SAML IDP](https://gluu.org/docs/gluu-server) >= 4.x.x, during Gluu CE installation it will ask you `Install Shibboleth SAML IDP` and you need to install SAML IDP into your Gluu CE. [Check here for more details about Gluu Server](https://gluu.org/docs/gluu-server)

# Terminology

1. IDP
It stand for Identity Provider. It is just a SAML server which follow the SAML Open Standard and provide authentication and authorization facilities. 

For Example: Shibboleth SAML IDP which comes with Gluu CE.

2. SP
Service Provider is the application or software which you are using to access facilities and features. 

For example: You have one `File Storage` application where you are storing your all data. Before accessing this data, it prompt your for security. So your `File Storage` application use `Gluu Shibboleth SAML IDP` to authenticate you and secure your data. In  this 


# What is SAML?

SAML is Security Assertion Markup Language where is define some open standard to exchanging authentication and authorization data between IDP(Indetity Provider) and SP(Service Provider).