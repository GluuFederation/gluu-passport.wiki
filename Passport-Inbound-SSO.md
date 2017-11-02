# IDP Login using Passport.js 

## Overview

The Gluu Server uses a component called Passport.js to enable organizations to send users from their Gluu Server to an external identity provider (IDP) for login (this concept is also known as: **inbound single sign-on**). Passport not only normalizes authentication, it also provides a standard mapping for user claims.

Passport is an Express-based web application. We've modified it to call oxTrust APIs for its non-static configuration. Because its configuration is stored centrally in LDAP, you can scale Passport even in clustered topologies.

The Gluu Server uses the [SAML IDP MultiAuthn interception script](https://github.com/GluuFederation/oxAuth/blob/evolveip/Server/integrations/idp/IdpMultiAuthnExternalAuthenticator.py) to enable inbound SAML single sign-on.

Post-authentication, this script uses just-in-time provisioning to add users to the Gluu LDAP server if a local account does not already exist. In this way, the Gluu SAML and OpenID Connect providers can gather claims and maintain SSO as normal.


## Prerequisites
- A Gluu Server with Passport.js installed during setup ([Installation Instructions](https://github.com/GluuFederation/gluu-passport#setup-passportjs-with-gluu));
- [IDP MultiAuthn interception script](https://github.com/GluuFederation/oxAuth/blob/evolveip/Server/integrations/idp/IdpMultiAuthnExternalAuthenticator.py).

## Sequence Diagram

Below is a sequence diagram to help clarify the workflow for user
authentication and provisioning. 

![Sequence Diagram](sequence-diagram.png "Title")

1. User-Agent call gluu for Authentication with provided IDP name as base64 encoded json in state param like state=`base64({"provider":"<idp_name>"})`
2. Gluu Sever multiauthn script check IDP name 
3. Gluu server calls Node-Passport server for JWT token.
4. Node-Passport server generates a JWT token and provides it in response to Gluu server.
5. Gluu Server multiauthn script prepare URL for passport server with provided IDP
6. Gluu server requests Node-Passport server with JWT token to authenticate user for IDP provider.
7. Node-Passport server will redirect user to IDP provider.
8. After successful authentication of user, IDP will callback Node-Passport server along with user details and access token.
9. Node-Passport server will redirect back to Gluu server with user details and access token.
10. Gluu server’s interception script will check if the user exists in LDAP server. If the user exists then the user will be logged into the system. 
If not, then interception script will create a new user with the required details and log the user into the system.

	

# Configurations for saml strategy.

#### Base configuration for the Gluu Server.
To use IDP Login using Passport.js we need to perform some changes to gluu serve's configurations.

###### configuration of gluu server include following steps.

1) Add/update passport strategy for [IDP MultiAuthn interception script](https://github.com/GluuFederation/oxAuth/blob/evolveip/Server/integrations/idp/IdpMultiAuthnExternalAuthenticator.py).
1) Enable passport strategy
1) Create passport-saml-config.json for Onboarding new IDP's
1) configurations for passport server.

>Check configuration of [gluu server page](https://github.com/GluuFederation/gluu-passport/wiki/configuration-for-the-Gluu-Server) for detailed instructions. 



#### SP Configuration.

This will generate SP metadata for IDP with name `<idp_name>.xml` on location `/etc/gluu/node/passport/server/idp-metadata`
this metadata is accessible through url `https://<hostname>/passport/auth/meta/idp/<idp_name>` and can be shared with IDP provider.


		
### How to use
You need to follow some important steps to use this project for that be sure to follow the [How to use page](https://github.com/GluuFederation/gluu-passport/wiki/How-to-use).
		
		