# IDP Login using Passport.js 

## Overview

The Gluu Server uses a component called Passport.js to enable organizations to send users from their Gluu Server to an external identity provider (IDP) for login (this concept is also known as: **inbound single sign-on**). Passport not only normalizes authentication, it also provides a standard mapping for user claims.

Passport is an Express-based web application. We've modified it to call oxTrust APIs for its non-static configuration. Because its configuration is stored centrally in LDAP, you can scale Passport even in clustered topologies.

The Gluu Server uses the [SAML IDP MultiAuthn interception script](https://raw.githubusercontent.com/GluuFederation/oxAuth/master/Server/integrations/idp/IdpMultiAuthnExternalAuthenticator.py) to enable inbound SAML single sign-on.

Post-authentication, this script uses just-in-time provisioning to add users to the Gluu LDAP server if a local account does not already exist. In this way, the Gluu SAML and OpenID Connect providers can gather claims and maintain SSO as normal.


## Prerequisites
- A Gluu Server with Passport.js installed during setup ([Installation Instructions](https://github.com/GluuFederation/gluu-passport#setup-passportjs-with-gluu));
- [IDP MultiAuthn interception script](https://raw.githubusercontent.com/GluuFederation/oxAuth/evolveip/Server/integrations/idp/IdpMultiAuthnExternalAuthenticator.py).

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

	

###  Configurations for saml strategy.

#### Base configuration for the Gluu Server.

During installation of the Gluu Server select `yes` to install Passport.js when prompted.

1. Navigate to `Configuration` > `Manage Custom Scripts`.
2. Enable Passport script in `Person Authentication` tab. ![Enable passport](https://github.com/GluuFederation/gluu-passport/blob/master/img/passport/enable-passport.png)
3. Click on `update` at the end of the page.![update](https://github.com/GluuFederation/gluu-passport/blob/master/img/passport/auth-update.png)
4. Enable UMA authorization policy in `UMA authorization policy` tab.![uma-enable](https://github.com/GluuFederation/gluu-passport/blob/master/img/passport/uma-policies.png)
5. Click on `update`.
6. To set the strategies navigate to `Configuration` > `Manage Authentication` > `Default Authenticaion`
8. Click on `Passport Authentication Method` tab and `Passport Support` to enabled.![enable-authentication](https://github.com/GluuFederation/gluu-passport/blob/master/img/passport/enable-authentication.png)
9. Add `passport-inboundSAML` as strategy using `Add Strategy` field value. more details can be found on Following [relative link](https://github.com/GluuFederation/gluu-passport/wiki/Steps-for-creating--SAML_IDP_MultiAuthn_interception_script)
.
10. Add configuration json file `passport-saml-config.json` containing IDP information in `/etc/gluu/conf`
11. Once the configuration and settings have been entered, restart the passport service or Gluu Server by following the below instructions:
    
    a. Login to chroot.
    
    b. Enter the following command to stop: `service passport stop`
    
    c. Enter the following command to start: `service passport start`

!!! Warning
	Strategies names and field names are case sensitive.

#### Onboarding new IDP's.

Add new IDP Configuration in /etc/gluu/conf/passport-saml-config.json file. A sample of IDP Configuration is given below:

```json
"idp1": {"entryPoint": "https://dev1.gluu.org/idp/profile/SAML2/POST/SSO",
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

		

#### SP Configuration.

Restart passport service. 

```sh 
service passport stop
service passport start
```

This will generate SP metadata for IDP with name `<idp_name>.xml` on location `/etc/gluu/node/passport/server/idp-metadata`
this metadata is accessible through url `https://<hostname>/passport/auth/meta/idp/<idp_name>` and can be shared with IDP provider.

#### Passport Server Configurations
		
For saml based authentication with passport. We need to enable saml by following steps:

```sh 
su - node
export PATH=$PATH:/opt/node/bin
cd /opt/gluu/node/passport
npm install passport-saml --save
```		
		

In file /opt/gluu/node/passport/server/routes/index.js add the route for saml.

```javascript
var passportSAML = require('../auth/saml').passport;
```

```javascript
//===================saml ==================== 
var entitiesJSON = JSON.parse(fs.readFileSync(__dirname + '/../config.json', 'utf8'));
for(key in entitiesJSON){
       router.post('/auth/saml/'+key+'/callback',
                        passportSAML.authenticate(key, {
                                failureRedirect: '/passport/login'
                        }),
                        callbackResponse);

       router.get('/auth/saml/'+key+'/:token',
                        validateToken,
                        passportSAML.authenticate(key));
}

```

Exposing metadata through global url

```javascript
router.get('/auth/meta/idp/:idp',
        function (req, res){
                var idp = req.params.idp;
                logger.info(idp);
                fs.readFile(__dirname + '/../idp-metadata/'+idp+'.xml', (e, data) =>
                {
                        if (e)
                                res.status(404).send("Internal Error");
                        else
                                res.status(200).set('Content-Type', 'text/xml').send(String(data));
                });
        });


```

In file /opt/gluu/node/passport/server/auth/configureStrategies.js add the support for saml strategy.

```javascript
var SamlStrategy = require('./saml');
```

```javascript
        //SamlStrategy
        if (data.passportStrategies.saml) {
            logger.log('info', 'Saml Strategy details received');
            logger.sendMQMessage('info: Saml Strategy details received');
            SamlStrategy.setCredentials(data.passportStrategies.saml);
        }
```

Put saml strategy file name `saml.js` from gluu-passport repo on path `/opt/gluu/node/passport/server/auth/`

Now restart passport service. 

```sh 
service passport stop
service passport start
```
		