# SAML SSO IDP Initiated Flow

In this blog, I am going to describe you about SAML SSO IDP Initiated flow with Gluu Shibboleth IDP.

# Before Start

Before start, try to implement [SAML SSO with Gluu Shibboleth: SP Initiated Flow](https://github.com/kdhttps/node-passport/wiki/SAML-SSO-with-Gluu-Shibboleth:-SP-Initiated-Flow), this is simple and general used flow which you will understand it easily. One more reason to do this is you need same configuration.

# Prerequisite

- Check my blog on [SAML SSO with Gluu Shibboleth: SP Initiated Flow](https://github.com/kdhttps/node-passport/wiki/SAML-SSO-with-Gluu-Shibboleth:-SP-Initiated-Flow)

# IDP Initiated flow

```
www.websequencediagrams.com

title SAML SSO IDP-Initiated Flow

User->IDP: user request to IDP Unsolicited endpoint with required param providerId(entityId)
IDP->IDP: authenticate the user
IDP->SP: send SAML assertion response to SP ACS URL
SP->SP: SP validated the SAML assertion and get userinfo
SP->User: allow user to use the resources
```

![idp-initiated](https://user-images.githubusercontent.com/39133739/93489003-a1634d80-f924-11ea-8569-3b007104ef11.png)

# Implementation

## User request to IDP

Before implementation you need some strong reason to do this because for me it is still sound weird that flow start from IDP. I didn't faced any real time problem yet for this flow.

For now let's assume, on your open website, there is on link or button to access some resources or feature. This link or button has the request like below.

```
HTTP GET

https://gluu.mali.org/idp/profile/SAML2/Unsolicited/SSO?providerId=passport_saml_rp
```

You can pass some more query parameters in request:

1. `providerId` is the `entityId`. It is recommended. You can find it in SP metadata file that we generated in SP-initiated flow. IDP get to know on this parameter that which SP it need to send SAML assertion after user authentication.



