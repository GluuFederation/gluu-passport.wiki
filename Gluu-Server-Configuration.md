## Steps for configuring the Gluu Server for inbound SAML IDP login using Passport.js

During installation of the Gluu Server select `yes` to install Passport.js when prompted.

1. Navigate to `Configuration` > `Manage Custom Scripts`.
1. Enable Passport script in `Person Authentication` tab. ![Enable passport](https://github.com/GluuFederation/gluu-passport/blob/master/img/passport/enable-passport.png)
1. We need to update existing script with [IDP MultiAuthn interception script](https://github.com/GluuFederation/oxAuth/blob/evolveip/Server/integrations/idp/IdpMultiAuthnExternalAuthenticator.py). so open link and copy script and replace passport script with script in the link. If you do not want to replace current script and add new one You can do That as well.For that you can add passport-inboundSAML as new strategy using oxTrust.Follow this link for details [link](https://github.com/GluuFederation/gluu-passport/wiki/Steps-for-creating--SAML_IDP_MultiAuthn_interception_script).
1. Click on `update` at the end of the page.![update](https://github.com/GluuFederation/gluu-passport/blob/master/img/passport/auth-update.png)
1. Enable UMA authorization policy in `UMA authorization policy` tab.![uma-enable](https://github.com/GluuFederation/gluu-passport/blob/master/img/passport/uma-policies.png)
1. Click on `update`.
1. To set the strategies navigate to `Configuration` > `Manage Authentication` > `Default Authenticaion`
1. Click on `Passport Authentication Method` tab and `Passport Support` to enabled.![enable-authentication](https://github.com/GluuFederation/gluu-passport/blob/master/img/passport/enable-authentication.png)
1. Add configuration json file `passport-saml-config.json` containing IDP information in `/etc/gluu/conf`
1. Once the configuration and settings have been entered, restart the passport service or Gluu Server by following the below instructions:
    
    a. Login to chroot.
    
    b. Enter the following command to stop: `service passport stop`
    
    c. Enter the following command to start: `service passport start`

!!! Warning
	Strategies names and field names are case sensitive.

#### Onboarding new IDP's.

Add new IDP Configuration in /etc/gluu/conf/passport-saml-config.json file. A sample of IDP Configuration is given below:

```json
{"idp1": {"entryPoint": "https://dev1.gluu.org/idp/profile/SAML2/POST/SSO",
                "issuer": "urn:test:example",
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

In above snippet replace "idp1" with the name of IDP for which IDP configuration needed to be added. It has following keys:
		
		- `entryPoint` is mandatory field which is identity provider entry point is the address to authenticate through SAML SSO. 
		- `issuer` is mandatory field which is issuer string supply to identity provider.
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