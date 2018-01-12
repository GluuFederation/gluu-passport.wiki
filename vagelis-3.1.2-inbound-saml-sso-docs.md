# **Inbound SAML authentication scenario using Passport.js**

## **Overview**

Inbound SAML scenario enables you to configure your Gluu Server to delegate user authentication to an external SAML IDP.

The Gluu Server supports two main approaches to inbound SAML. Which method to choose depends on how many external IDPs you need to support at once.

### One external IDP
_**(TODO: this path isn't tested)**_ If you only need to support one external IDP, i.e. it is a one-off integration, you can use the [SAML interception script](https://github.com/GluuFederation/oxAuth/tree/evolveip/Server/integrations/saml) to send users the the external IDP for authentication.

### Multiple external IDPs
If you have a requirement to support many external IDPs and in order to enable the inbound SAML SSO, you should use the Passport module as described in the following sections below.

Post-authentication, if a local account doesn't already exist for an user, the script performs just-in-time provisioning, adding it to the Gluu OpenLDAP server's database. Thus Gluu's SAML IDP and OpenID Connect Provider can aggregate users' personal data (attributes/claims) locally and provide SSO experience during subsequent requests for their identity from remote parties utilizing OpenID Connect, SAML or CAS protocols.

The steps for configuring Gluu Server for inbound SAML scenario using Passport.js are as follows:

1. [Enable Passport.js framework in Gluu](https://github.com/GluuFederation/Inbound-SAML-Demo/wiki/3.1.2-inbound-SAML-SSO-instructions#enable-passportjs-framework-in-gluu)
2. [Configure Passport.js](https://github.com/GluuFederation/Inbound-SAML-Demo/wiki/3.1.2-inbound-SAML-SSO-instructions#configure-passportjs)

> !!! NOTE: Previous versions of the Gluu Server relied on Asimba for inbound SAML authentication scenarios. Documentation on setups based on Asimba can still be found here. As of now, for setups utilizing the most recent Gluu CE packages it's recommended to use Passport.js for implementing it.

 ## **Prerequisites**
A Gluu Server CE 3.1.2 already installed with the Passport module enabled as well. the Passport module is enabled during the setup.py script's phase (for more information please read the installation instructions) _**(TODO: Installation Instructions link is missing)**_
