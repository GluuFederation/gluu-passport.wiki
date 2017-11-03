# Configuring the Gluu Server for inbound SAML using Passport.js

## Requirements
* When you run `setup.py` during installation of your Gluu Server, select `yes` to install Passport.js

## Configuration Steps
1. Navigate to the `Configuration` > `Manage Custom Scripts` > `Person Authentication` tab.
1. Enable the `passport` script ![Enable passport](https://github.com/GluuFederation/gluu-passport/blob/master/img/passport/enable-passport.png)
1. Update the existing script with [IDP MultiAuthn interception script](https://github.com/GluuFederation/oxAuth/blob/evolveip/Server/integrations/idp/IdpMultiAuthnExternalAuthenticator.py). If you do not want to replace the current script, you can add new one. For that you can add passport-inboundSAML as new strategy using oxTrust. Follow this link for details [link](https://github.com/GluuFederation/gluu-passport/wiki/Steps-for-creating--SAML_IDP_MultiAuthn_interception_script).
1. Click on `update` at the end of the page.![update](https://github.com/GluuFederation/gluu-passport/blob/master/img/passport/auth-update.png)
1. Enable UMA authorization policy in `UMA authorization policy` tab.![uma-enable](https://github.com/GluuFederation/gluu-passport/blob/master/img/passport/uma-policies.png)
1. Click on `update`.
1. Optional: To make passport the default authentication workflow, navigate to `Configuration` > `Manage Authentication` > `Default Authenticaion` Click on `Passport Authentication Method` tab and `Passport Support` to enabled.![enable-authentication](https://github.com/GluuFederation/gluu-passport/blob/master/img/passport/enable-authentication.png)
1. Add configuration JSON file `passport-saml-config.json` containing IDP information in `/etc/gluu/conf`
1. Once the configuration and settings have been entered, restart the passport service :

```  
  # service passport stop
  # service passport start
```
#### Onboarding a new IDP

Add new IDP Configuration in the `/etc/gluu/conf/passport-saml-config.json` file. A sample of IDP Configuration is given below:

```json
{"idp1": {"entryPoint": "https://dev1.gluu.org/idp/profile/SAML2/POST/SSO",
                "issuer": "urn:test:example",
                "cert": "<too long to paste in here...>",
                "identifierFormat": "urn:oasis:names:tc:SAML:2.0:nameid-format:transient",
                "authnRequestBinding": "HTTP-POST",
                "additionalAuthorizeParams": "{ providerId: 'test' }",
                "skipRequestCompression": "true",
                "reverseMapping": {
                        "email" : "email",
                        "username": "urn:oid:0.9.2342.19200300.100.1.1",
                        "displayName": "urn:oid:2.16.840.1.113730.3.1.241",
                        "id":  "urn:oid:0.9.2342.19200300.100.1.1",
                        "name": "urn:oid:2.5.4.42",
                        "givenName": "urn:oid:2.5.4.42",
                        "familyName": "urn:oid:2.5.4.4",
                        "provider" :"issuer"
                }
        }
}
```
                - The key is what you will use to identify this idp when you call the OpenID Connect `authorize` endpoint
		- `entryPoint` REQUIRED. SAML SSO profile endpoint 
		- `issuer` Preferably the entityID of the IDP
		- `identifierFormat` if true, name identifier format to request from identity provider.
		- `authnRequestBinding` if set to HTTP-POST, will request authentication from IDP via HTTP POST binding, otherwise defaults to HTTP Redirect.
		- `additionalAuthorizeParams` dictionary of additional query params to add to 'authorize' requests.
		- `skipRequestCompression` if set to true, the SAML request from the service provider won't be compressed.
		- `cert` Identity Provider's public PEM-encoded X.509 certificate using the cert configuration key. The `BEGIN CERTIFICATE` and `END CERTIFICATE` lines should be stripped out and the certificate should be provided on a single line.
		- `reverseMapping` is IDP representation of user fields
		- `email` is the user email
		- `username` is username of user
		- `displayName` is Display Name of user
		- `id` is userid for user.
		- `name` is full name of user
		- `givenName` is first name of user
		- `familyName` is last name of user

		
>After completing gluu server configuration we need to configure gluu's passport server As well. Follow [Passport Server Configurations](https://github.com/GluuFederation/gluu-passport/wiki/Passport-Server-Configurations) for that.