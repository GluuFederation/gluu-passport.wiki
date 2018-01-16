# **Inbound SAML authentication scenario using the passport module**

## **Overview**

Inbound SAML scenario enables you to configure your Gluu Server to delegate user authentication to an external SAML IDP.

The Gluu Server supports two main approaches to inbound SAML. Which method to choose depends on how many external IDPs you need to support at once.

### One external IDP
If you only need to support one external IDP, i.e. it is a one-off integration, you can use the [SAML interception script](https://github.com/GluuFederation/oxAuth/tree/evolveip/Server/integrations/saml) to send users the the external IDP for authentication.

### Multiple external IDPs
If you have a requirement to support many external IDPs and in order to enable the inbound SAML SSO, you should use the Passport module as described in the following sections below.

Post-authentication, if a local account doesn't already exist for an user, the script performs just-in-time provisioning, adding it to the Gluu OpenLDAP server's database. Thus Gluu's SAML IDP and OpenID Connect Provider can aggregate users' personal data (attributes/claims) locally and provide SSO experience during subsequent requests for their identity from remote parties utilizing OpenID Connect, SAML or CAS protocols.

The steps for configuring Gluu Server for inbound SAML scenario using Passport.js are as follows:

1. [Enable passport module in Gluu](https://github.com/GluuFederation/gluu-passport/wiki/vagelis-3.1.2-inbound-saml-sso-docs#enable-passport-module-in-gluu)
2. [Configure passport module](https://github.com/GluuFederation/gluu-passport/wiki/vagelis-3.1.2-inbound-saml-sso-docs#configure-passport-module)
3. [Deployment of custom login pages](https://github.com/GluuFederation/gluu-passport/wiki/vagelis-3.1.2-inbound-saml-sso-docs#deployment-of-custom-login-pages)

> !!! NOTE: Previous versions of the Gluu Server relied on Asimba for inbound SAML authentication scenarios. Documentation on setups based on Asimba can still be found here. As of now, for setups utilizing the most recent Gluu CE packages it's recommended to use Passport.js for implementing it.

 ## **Prerequisites**
A Gluu Server CE 3.1.2 already installed with the Passport module enabled as well. the Passport module is enabled during the setup.py script's phase (for more information please read the installation instructions) _**(TODO: Installation Instructions link is missing)**_

## ****Sequence Diagram****
_**(TODO: sequence diagram is missing and following steps may need to be revised)**_
1. The user-agent (usually a web browser) calls one of the Gluu Server's endpoints after being redirected there by a remote party, and requests user's personal data. The remote party has an option of providing the target remote IDP name that the user wants to use for authentication. The authentication takes place into the Gluu server using an encapsulated  base64-encoded JSON object in the state url query parameter of the OpenID Connect authorization request (for example the JSON may take the following form: `base64({"salt":"<SALTVALUE>",provider":"<idp_name>"});` _**(TODO: is this valid)**_

2. As a session for the user doesn't exist in the Gluu Server, the user-agent is redirected to the oxAuth component for authentication. This triggers the SAML Multi-IDP Authentication script; depending on how it was called, the script either retrieves the target IDP's name from the state parameter, or just presents an IDP selection page to the user, waiting for him to select an IDP

3. The script calls the Gluu Server's passport module requesting a JWT token

4. The passport module generates a JWT token and returns it back to the Gluu Server

5. The script constructs an URL which the passport module will need in order the delegate user's authentication to the selected IDP

6. The script makes a request to the Gluu Server's passport module including the JWT token, and initiates the authentication flow

7. The passport module redirects the user to the specified external SAML IDP

8. After successful user authentication, the IDP calls back the passport module, and passes the SAML response with user's personal data to it

9. The passport module will redirect back to the Gluu Server transferring the user's details and the access token as well

10. The multiauthn interception script will check if the user exists in the Gluu's OpenLDAP server as follows:
a. If the user exists then the user will be logged into the system.
b. If the user does not exist, the interception script will create first a new user in the Gluu OpenLDAP server and afterwards, it will log the user into the system.

## **Enable passport module in Gluu**

Make sure you have deployed Passport.js during installation of your Gluu Server.

Then follow the next steps:

1. Navigate to `Configuration `> `Manage Custom Scripts`;
2. In the `Person Authentication` tab, find and enable the existing Passport script;

_**(TODO: add image enable_passport_01.png)**_

3. Update the existing content in the Script field with the [ IDP MultiAuthn interception script](https://github.com/GluuFederation/oxAuth/blob/master/Server/integrations/passport/PassportExternalAuthenticator.py)

> !!! Note Rather than replacing the existing script, you can also add a new strategy by scrolling to the bottom of the page.

4. Click on `update `at the end of the page.

_**(TODO: add image update_passport_02.png)**_

5. Now navigate to `Configuration `>` Manage Authentication` > `Passport Authentication Method`
6. Select "Enabled" from `Passport Support` drop-down list;****

_**(TODO: add image passport_auth_method_03.png)**_

7. Once the configuration and settings have been entered, restart the passport service by following the below instructions:

    7.1. Login to chroot.

    7.2. Enter the following command to stop: `service passport stop`

    7.3. Enter the following command to start: `service passport start`

> !!! NOTE: In case that the passport is not available as service you can also restart the gluu server service
    
## Configure passport module

Starting with the Gluu Server CE 3.1.2 version, any instances installed with the passport component's Passport-SAML authentication strategy is now an internal part of the package. Therefore it shouldn't require fetching any additional components from the repositories as it did before. Please proceed straight to [configuring trust relationships with your external IDP(s)](https://github.com/GluuFederation/Inbound-SAML-Demo/wiki/3.1.2-inbound-SAML-SSO-instructions#configure-trust-relationships-with-external-idps) section in order to finalize the configuration, and then [testing the resulting setup](https://github.com/GluuFederation/Inbound-SAML-Demo/wiki/3.1.2-inbound-SAML-SSO-instructions#testing-the-resulting-setup). 

Alternatively, you can follow some steps being provided in this section in case you want either to re-initialize the passport modules's configuration or just customize its flows. More specifically, the auto-deployment script which is described below can be used for re-initializating the passport server. Please note that the script will override all the changes and will replace all of your customized files with the latest source code from repositories. For manual customizations its configuration files located under `/opt/gluu/node/passport/` may be modified.

### Initialization with setup script

1. Download or clone the [Github repo](https://github.com/GluuFederation/Inbound-SAML-Demo) project

2. Copy the "setup-script" directory and paste it into the Gluu Server's chroot container: `# cp -a <path to downloaded repo>/setup-script /opt/gluu-server-3.1.2/root/`

3. Go to Gluu Server's container root folder: `# service gluu-server-3.1.2 login`

4. Go to "setup-script" directory: `# cd ~/setup-script`

5. Run the `passport-setup.py` script (it may take some time as it involves the initialization of the node.js environment as well)

6. Follow the script's instructions in order to restart the `passport `and `oxauth `services 
> !!! NOTE: In case that the passport is not available as service you can also restart the gluu server service

7. Once the script has finished the execution, you might also need to run the `# chown node:node -R /opt/gluu/node/passport/ `command in order to se the appropriate file system's permissions as well

## Deployment of custom login page(s)

> !!! Note: the acquisition of those pages is required only if they are not already present under the `/opt/gluu/jetty/oxauth/custom/pages/auth/passport/` directory out of the box. Otherwise you can proceed straight to the step of verifying and editing (if necessary) the `passportpostlogin.xhtml` page as described below.

First, the Passport-SAML custom login page(s) must be installed. These will provide extended functionality in comparison with the default passport module's login page that is pre-packaged with the server instance. The defaut behaviour includes the ability to select remote IDPs following user's demands for authentication purposes.

1. Acquire the [full set of files](https://github.com/GluuFederation/oxAuth/tree/evolveip/Server/src/main/webapp/auth/passport) from the oxAuth repository and place it under the `/opt/gluu/jetty/oxauth/custom/pages/auth/passport/` directory. Then create the underlying directory structure as required, ad finally set the proper permissions for the new tree:

```
# yum -y install svn ("# apt-get install svn" for Debian/Ubuntu distros)
# mkdir -p /opt/gluu/jetty/oxauth/custom/pages/auth/
# cd /opt/gluu/jetty/oxauth/custom/pages/auth/
# svn checkout https://github.com/GluuFederation/oxAuth/branches/evolveip/Server/src/main/webapp/auth/passport
# rm -rf passport/.svn/
# chown -R jetty:jetty /opt/gluu/jetty/oxauth/custom/
```

2. Open the `/opt/gluu/jetty/oxauth/custom/pages/auth/passport/passportpostlogin.xhtml` file for editing, and make sure that the line #48 contains the following instruction as below:

`var userObj = JSON.parse(userQueryString);`

Then replace it with the following instruction:

`var userObj = JSON.parse(userQueryString.substring(0, userQueryString.indexOf('}') + 1));`

In the same file, also check the instruction in line #53, and make sure that it looks like:

`document.getElementById('loginForm')["loginForm:provider"].value = userObj.provider['_'];`

..and **NOT **like:

`document.getElementById('loginForm')["loginForm:provider"].value = userObj.provider;`

3. Finally restart the `passport` and `oxauth` services:
```
# service passport restart
# service oxauth restart
```
> !!! NOTE: In case that the passport is not available as service you can also restart the gluu server service

## Configure trust relationships with External IDP(s)

### Register External IDP(s) with home IDP

In order to make your passport module setup aware of any external IDPs so as your users are able to authenticate, some basic information are needed about them. By default the script expects to find this configuration into the `/etc/gluu/conf/passport-saml-config.json` file. Its formatted as a JSON object and each additional IDP is added as an embedded JSON object on itself there. A sample IDP configuration is provided below. After edits are done to this file the `passport` service must be restarted for them to be applied and new metadata to be generated:

`service passport restart`

> !!! Note In most cases, at this point the `passport-saml-config.json` file will be already present in the container. You just need to modify configurations in it as needed. If you'll have to create it manually, make sure "node" user have enough permissions to access it

Certificates used in this file must be in PEM (base64-encoded) format with "BEGIN" and "END" separators stripped, and must not contain any kind of line break characters (new line, carriage return, space etc) Next command may be used to transform an existing X.509, PEM-encoded certificate into text of required format: `# cat ~/your_cert.crt | grep -v '^---' | tr -d '\n'`

```
{"idp1": {"entryPoint": "https://idp.example.com/idp/profile/SAML2/POST/SSO",
                "issuer": "urn:test:example",
                "identifierFormat": "urn:oasis:names:tc:SAML:2.0:nameid-format:transient",
                "authnRequestBinding": "HTTP-POST",
                "additionalAuthorizeParams": "<Some additinal params json>",
                "skipRequestCompression": "true",
                "logo_img":"{Provider Logo url #1}",
                "enable":"true",
                "cert":"MIIDbDCCAlQCCQCuwqx2PNP...........YsMw==",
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
        },
 "idp2":{"entryPoint": "https://idp2.example.com/idp/profile/SAML2/POST/SSO",
                        "issuer": "urn:test2:example",
                        "identifierFormat": "urn:oasis:names:tc:SAML:2.0:nameid-format:transient",
                        "authnRequestBinding": "HTTP-POST",
                        "additionalAuthorizeParams": "<Some additinal params json>",
                        "skipRequestCompression": "true",
                        "logo_img":"{Provider Logo url #1}",
                        "enable":"true",
                        "cert":"AVDVfsgsdafkmiaAFJiasdfmpaf...........YsMw==",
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
> !!! Note All the given parameters are mandatory and must be included in the file; an empty string value can be used in cases when some of them are not required in a specific setup

Placeholder urls like `https://idp.example.com` must be replaced with the url of corresponding actual remote IDPs. Role of each property in the object is clarified below:

* `entryPoint` - IDP's entry point, an url of endpoint to which SAML request must be addressed
* `issuer` - string specifying `entityid` which Passport.js must use to represent itself in SAML requests sent to this IDP (thus it allows to use different `entityid` for each of registered IDPs, if needed)
* `identifierFormat` - name identifier's format to request from IDP
* `authnRequestBinding` - if set to "HTTP-POST", will request authentication from IDP via HTTP POST binding, otherwise defaults to HTTP Redirect.
* `additionalAuthorizeParams` - dictionary of additional query params to add to 'authorize' requests.
* `skipRequestCompression` - if set to "true", the SAML request from the service provider won't be compressed.
* `logo_img` - url pointing to logo this IDP should be represented with at Gluu's Passport login page.
* `enable` - if set to "true" this IDP is allowed to be used by users trying to become authenticated at this Gluu Server instance.
* `cert` - IDP's public PEM-encoded X.509 certificate with `BEGIN CERTIFICATE` and `END CERTIFICATE` tag lines stripped and all line breaking characters ("\n", "\r") removed.
* `reverseMapping` - an embedded JSON object defining how SAML attributes' names show be mapped to attributes used internally by Passport.js server:
    * `email` is the user email
    * `username` is username (uid) of user
    * `displayName` is Display Name of user
    * `id` is userid of user.
    * `name` is full name of user
    * `givenName` is the first name of user
    * `familyName` is the last name of user