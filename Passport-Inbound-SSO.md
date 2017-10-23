# External IDP Login using Passport.js 

## Overview

The Gluu Server uses a component called [Passport.js](http://passportjs.org/) to enable organizations to send users from their Gluu Server to an external identity provider (IDP) for login. Passport not only normalizes authentication, it also provides a standard mapping for user claims. 

Passport is an Express-based web application. We've modified it to call oxTrust APIs for its non-static configuration. Because its configuration is stored centrally in LDAP, you can scale Passport even in clustered topologies.

The Gluu Server uses the [IDP MultiAuthn interception script](https://raw.githubusercontent.com/GluuFederation/oxAuth/master/Server/integrations/idp/IdpMultiAuthnExternalAuthenticator.py) to enable login at an external IDP. 

This script is included in the Gluu Server default distribution. 

Post-authentication, this script uses just-in-time provisioning to add users to the Gluu LDAP server if a local account does not already exist. In this way, the Gluu SAML and OpenID Connect providers can gather claims and maintain SSO as normal.

## Prerequisites
- A Gluu Server with Passport.js installed during setup ([Installation Instructions](../installation-guide/index.md));
- [IDP MultiAuthn interception script](https://raw.githubusercontent.com/GluuFederation/oxAuth/master/Server/integrations/idp/IdpMultiAuthnExternalAuthenticator.py) (included in the default Gluu Server distribution).

## Sequence Diagram

Below is a sequence diagram to help clarify the workflow for user
authentication and provisioning. 

![Sequence Diagram](../img/user-authn/idp/sequence_diagram.png "Title")

1. User-Agent calls Gluu for Authentication with provided IDP name as base64 encoded JSON in state param like state=`base64({"provider":"<idp_name>"})`

2. Gluu Sever MultiAuthn script checks for the IDP name 

3. Gluu server calls Node-Passport server for JWT token.

4. Node-Passport server generates a JWT token and provides it in response to Gluu Server.

5. Gluu Server MultiAuthn script prepares URL for passport server with provided IDP

6. Gluu Server requests Node-Passport server with JWT token to authenticate user for IDP provider.

7. Node-Passport server will redirect user to idp provider.

8. After successful authentication of user, idp will callback Node-Passport server along with user details and access token.

9. Node-Passport server will redirect user back to Gluu server with user details and access token.

10. Gluu server’s interception script will check if the user exists in LDAP server. If the user exists then the user will be logged into the system. If not, the interception script will create a new user with the required details and log the user into the system.

## Setup Passport.js with Gluu

During installation of the Gluu Server select `yes` to install Passport.js when prompted.

1. Navigate to `Configuration` > `Manage Custom Scripts`.

2. Enable passport script in `Person Authentication` Tab.![Enable passport1](../img/user-authn/passport/enable-passport.png)

3. Click on `update` at the end of the page.![update](../img/user-authn/passport/auth-update.png)

4. Enable UMA authorization policy in `UMA authorization policy` tab.![uma-enable](../img/user-authn/passport/uma-enable.png)

5. Click on `update`.

6. To set the strategies navigate to `Configuration` > `Manage Authentication` > `Default Authenticaion`

7. Change the Default Authentication mode to `passport`

8. Click on `Passport Authentication Method` tab and `Passport Support` to enabled.![enable-authentication](../img/user-authn/passport/enable-authentication3.0.0.png)

9. Add `saml` as strategy using `Add Strategy` field value

10. Add configuration json file `passport-saml-config.json` containing idp information in `/etc/gluu/conf`

11. Once the configuration and settings have been entered, restart the 
passport service or Gluu Server by following the below instructions:
    
    a. Login to chroot.
    
    b. Enter the following command to stop: `service passport stop`
    
    c. Enter the following command to start: `service passport start`

!!! Warning
	Strategies names and field names are case sensitive.
	

###  Configurations for SAML strategy.

To enable SAML based authentication with passport, you need to enable SAML with passport:

```
sh 
su - node
export PATH=$PATH:/opt/node/bin
cd /opt/gluu/node/passport
npm install passport-saml --save
```


In the `passport-saml-config.json` file in the `/etc/gluu/conf/` directory, you need to configure the IDP information. 

It has following keys:

		- `entryPoint` identity provider entry point is the address to authenticate through SAML SSO. 
		- `issuer` issuer string supply to identity provider.
		- `identifierFormat` if true, name identifier format to request from identity provider.
		- `authnRequestBinding` if set to HTTP-POST, will request authentication from IDP via HTTP POST binding, otherwise defaults to HTTP Redirect.
		- `additionalAuthorizeParams` dictionary of additional query params to add to 'authorize' requests.
		- `skipRequestCompression` if set to true, the SAML request from the service provider won't be compressed.
		- `cert` Identity Provider's public PEM-encoded X.509 certificate using the cert configuration key. The `BEGIN CERTIFICATE` and `END CERTIFICATE` lines should be stripped out and the certificate should be provided on a single line..
		
		

In file `/opt/gluu/node/passport/server/routes/index.js` add the route for SAML:

```
javascript
var passportSAML = require('../auth/saml').passport;
```

```
javascript
//===================saml ==================== 
var entitiesJSON = JSON.parse(fs.readFileSync(__dirname + '/../config.json', 'utf8'));
for(key in entitiesJSON){
       if(entitiesJSON.hasOwnProperty(key)){
                router.post('/auth/saml/'+key+'/callback',
                        passportSAML.authenticate(key, {
                                failureRedirect: '/passport/login'
                        }),
                        callbackResponse);

                router.get('/auth/saml/'+key+'/:token',
                        validateToken,
                        passportSAML.authenticate(key));
        }
}

```

Exposing metadata through global url:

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

In file `/opt/gluu/node/passport/server/auth/configureStrategies.js` add the support for SAML strategy.

```
javascript
var SamlStrategy = require('./saml');
```

```
javascript
         //SamlStrategy
        if (data.passportStrategies.saml) {
            logger.log('info', 'Saml Strategy details received');
            logger.sendMQMessage('info: Saml Strategy details received');
            SamlStrategy.setCredentials(data.passportStrategies.saml);
        }
```

Now restart the passport service:  

```
sh 
service passport stop
service passport start
```

This will generate metadata for the IDP with the name `idp_name` on url `https://<hostname>/passport/auth/meta/idp/<idp_name>` and we can share that metadata with provider.
		

 
