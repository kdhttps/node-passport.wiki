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

User->IDP: user request to IDP Unsolicited endpoint with required parame providerId(entityId)
IDP->IDP: authenticate the user
IDP->SP: send SAML assertion response to SP ACS URL
SP->SP: SP validated the SAML assertion and get userinfo
SP->User: allow user to use the resources
```

![idp-initiated](https://user-images.githubusercontent.com/39133739/93489003-a1634d80-f924-11ea-8569-3b007104ef11.png)

