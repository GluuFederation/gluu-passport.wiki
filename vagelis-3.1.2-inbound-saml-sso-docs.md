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
4. [Configure trust relationships with external IDP(s)](https://github.com/GluuFederation/gluu-passport/wiki/vagelis-3.1.2-inbound-saml-sso-docs#configure-trust-relationships-with-external-idps)
5. [Testing the resulting setup](https://github.com/GluuFederation/gluu-passport/wiki/vagelis-3.1.2-inbound-saml-sso-docs#testing-the-resulting-setup)
6. [Implement discovery ("WAYF")](https://github.com/GluuFederation/gluu-passport/wiki/vagelis-3.1.2-inbound-saml-sso-docs#implement-discovery-wayf)
7. [Troubleshooting tooltips](https://github.com/GluuFederation/gluu-passport/wiki/vagelis-3.1.2-inbound-saml-sso-docs#troubleshooting-tooltips)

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

![](https://github.com/GluuFederation/docs-ce-prod/blob/3.1.2/3.1.2/source/img/user-authn/passport/enable_passport_01.png)

3. Update the existing content in the Script field with the [ IDP MultiAuthn interception script](https://github.com/GluuFederation/oxAuth/blob/master/Server/integrations/passport/PassportExternalAuthenticator.py)

> !!! NOTE: Rather than replacing the existing script, you can also add a new strategy by scrolling to the bottom of the page.

4. Click on `update `at the end of the page.

![](https://github.com/GluuFederation/docs-ce-prod/blob/3.1.2/3.1.2/source/img/user-authn/passport/update_passport_02.png)

5. Now navigate to `Configuration `>` Manage Authentication` > `Passport Authentication Method`
6. Select "Enabled" from `Passport Support` drop-down list;

![](https://github.com/GluuFederation/docs-ce-prod/blob/3.1.2/3.1.2/source/img/user-authn/passport/passport_auth_method_03.png)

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

> !!! NOTE: The acquisition of those pages is required only if they are not already present under the `/opt/gluu/jetty/oxauth/custom/pages/auth/passport/` directory out of the box. Otherwise you can proceed straight to the step of verifying and editing (if necessary) the `passportpostlogin.xhtml` page as described below.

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

In order to make your passport module setup aware of any external IDPs (so as your users are able to authenticate) some basic information are needed about them. By default the script expects to find this configuration into the `/etc/gluu/conf/passport-saml-config.json` file. It is formatted as a JSON object and each additional IDP is introduced as an embedded JSON object as well. A sample IDP configuration is provided below. Once the modifications are done, the `passport` service must be restarted in order to apply the changes and to generate the new metadata files:

`service passport restart`

> !!! NOTE: In most cases, at this point the `passport-saml-config.json` file will be already present into the container. In this case, you just need to modify the configurations as required. Hoewever, if you need to create it manually, make sure first that the "node" user has enough permissions to access it

> !!! NOTE: The certificates used in this file must follow the PEM (base64-encoded) format with the "BEGIN" and "END" separators stripped, and it must not contain any kind of line break characters (new line, carriage return, space etc). The next command can be used to transform an existing X.509, PEM-encoded certificate into text of the required format: `# cat ~/your_cert.crt | grep -v '^---' | tr -d '\n'`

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
> !!! NOTE: All the given parameters are mandatory and must be included in the file; an empty string value can also be used in cases where a specific format for the value is not needed

Placeholder URLs like `https://idp.example.com` must be replaced with the URLs of corresponding actual remote IDPs. The meaning of each property is described in detail below:

* `entryPoint` - IDP's entry point, an endpoint's URL where a SAML request must be sent to
* `issuer` - A string specifying an `entityid`. This is used by the passport module for representing itself in SAML requests that are sent to the IDPs (thus it allows using different `entityid` values for every registered IDP)
* `identifierFormat` - The name of the identifier's format
* `authnRequestBinding` - If set to "HTTP-POST", then a request authentication against the IDP is done via an HTTP POST binding, otherwise defaults to HTTP Redirect
* `additionalAuthorizeParams` - A dictionary of additional query params which can be added in order to 'authorize' requests
* `skipRequestCompression` - If set to "true", then the SAML request from the service provider will not be compressed.
* `logo_img` - A URL pointing to the IDP's logo. It is used by the Gluu's Passport login page
* `enable` - If set to "true", then this IDP is allowed to be used by users that try to get authenticated in the current Gluu Server 
* `cert` - The IDP's public PEM-encoded X.509 certificate with the `BEGIN CERTIFICATE` and `END CERTIFICATE` tag lines. The lines are stripped and all line breaking characters ("\n", "\r") are removed.
* `reverseMapping` - An embedded JSON object defining how the SAML attributes' names can be mapped to attributes that are used internally by the passport module:
    * `email` the user's email
    * `username` the user's username (uid) 
    * `displayName` a display name for the user
    * `id` the user's userid
    * `name` the user's full name
    * `givenName` the user's first name
    * `familyName` the user's last name

### Register Passport's SP with external IDPs

Your passport module (server) will generate the SAML SP metadata for every IDP that is listed into the `passport-saml-config.json` file. The next step is to register this SP (in order to create a trust relationship between the IDP and the passport SP) to all remote IDPs which will being sent users for authentication. 

The metadata are published as URLs similar to this `https://<hostname>/passport/auth/meta/idp/<IDP-id-from-passport-saml-config>` format. They can also be found under the `/opt/gluu/node/passport/server/idp-metadata` directory within Gluu's container. Moreover they can also be copied and be uploaded to remote IDPs.

The actual process of creating the trust will differ among the IDP implementations. For example, for cases where a remote IDP is represented by another Gluu Server CE instance, then please consult the relevant [documentation page](https://gluu.org/docs/ce/3.1.2/admin-guide/saml/#create-a-trust-relationship) for more details. In case of any other SAML IDP implementations, then consult their corrsponding documentation too.

> !!! NOTE: The passport module (server) will generate metadata only when all the required data have been provided properly into the `passport-saml-config.json` file

> !!! NOTE: When registering a passport module (server) SP to every remote IDP, you must ensure that at least the `username` and `email` attributes are provided properly by it for each user

## Testing the resulting setup

A simple test for any Passport authentication scenario, can be done by composing an OpenID Connect authorization request URL and by triggering the corresponding custom authentication script in your Gluu Server. For Passport-SAML scenarios, the Gluu team proudly presents the "Proxy-client" Demo app which is described below in this section.

The special composition of the `state` URL query parameter allows any OpenID Connect-enabled applications to be able to enforce a Passport-SAML strategy. Such a strategy will use a specific IDP for the current user by pre-selecting it in advance.

### Testing with the Demo app

The `Proxy-client` demo application relies on the node.js framework and has been developed by the Gluu team to test the Inbound SAML scenario powered by the relevan Passport module. The project requires the latest version of node.js to be installed on the machine where the app will be running.

To configure the application follow the steps below:

1. Download directly the [project's file](https://github.com/GluuFederation/Inbound-SAML-Demo) or clone the project from github `# git clone ttps://github.com/GluuFederation/Inbound-SAML-Demo`
2. Register a new OIDC client to your Gluu Server; the following properties must be set as specified below:

    2.1. "Redirect login uri" contains the `http://localhost:3000/profile/` URI

    2.2. "Grant types" contains `authorization_code` and `implicit` values

    2.3. "Response types" contains `code` and `id_token` values

    2.4. "Client secret" must not be empty

3. Edit the `client-config.json` file inside the application's main directory and provide proper values for the `ClientID` (the `inum` attribute found in client's properties after it has been registered to Gluu Server), `clientSecret`, and `hostname` (FQDN of your Gluu Server host) properties
4. Copy the `passport-saml-config.json` which was used during [registering external IDPs for Passport Inbound SSO](https://github.com/GluuFederation/gluu-passport/wiki/vagelis-3.1.2-inbound-saml-sso-docs#configure-trust-relationships-with-external-idps) into Demo app's main directory
5. Make sure that the Demo app's main directory in the console, is the current working directory. Then please execute the following commands:

    5.1. `# npm install`

    5.2. `# node server.js`

6. Open a web browser and navigate to `http://localhost:3000`. Then select one of the IDPs displayed on the page in order to initiate the test flow. Eventually you should be redirected to the chosen IDP following the Inbound SAML flow
![](https://github.com/GluuFederation/Inbound-SAML-Demo/raw/master/images/demo_1.png)
7. After logging in the IDP, you'll be redirected back to your Gluu Server instance where you might be asked to authorize the release of your personal data to the Demo app 
![](https://github.com/GluuFederation/Inbound-SAML-Demo/raw/master/images/demo_2.png)
8. After giving your consent to release requested claims you'll be sent back to the Demo app with an authorization code which is needed for retrieving your personal data
9. The application will display the retrieved claims using the code on its "/profile" page 
![](https://github.com/GluuFederation/Inbound-SAML-Demo/raw/master/images/demo_3.png)
Video featuring the Demo app in action can be found [here](https://www.youtube.com/watch?v=ubhDgGU8C8s&feature=youtu.be)

### Generation of suitable authorization urls

This section describes a composition of an OIDC authorization url which is generated by an application and which is used for its integration with the Gluu Server. The underlying authentication method is the Inbound SAML powered by the Passport module. The method can be used in authenticating users, or in manually testing the Passsport-SAML authentication scenario (for the latter some OIDC client's registration must still exist in your Gluu Server so as you can reference it in the URL itself). 
The selection of the Passport custom script authentication method in Gluu, can be achieved either by passing its id into `acr_values` url query parameter, or by assigning it as the default `acr_value` for this client. In a correctly configured instance such a request will trigger the login flow presenting the Gluu's Passport login page. This page allows to select the desired authentication method. In case that the Passport-SAML strategy is used along with the id of a remote IDP (that is provided via the `state` url query parameter), the login page is not displayed and the user is redirected to the pre-selected remote IDP immediately.

This article describes the [API](https://gluu.org/docs/ce/api-guide/openid-connect-api/#requestauthorizationget) which can be used in learning additional features around the URL's query parameters. Additional information arounf OIDC specification can also be found at [OIDC core spec paper](http://openid.net/specs/openid-connect-core-1_0.html).

A brief summary of the available URL's query parameters are described below:

1. `clientid` (required) - the id of the OIDC client that sends the request (its `inum` attribute in the Gluu Server; the client's registration entry must already exist in the Gluu Server) 
2. `state` (required) - either an opaque random string, or a base64 encoded JSON with the following format: {"salt":"<salt_value>","provider":"<idp_id>"}; if the latter approach is used and a remote IDP with such an id is registered with the Passport module (server), it will be automatically used in the Inbound SAML scenario (no IDP selection page is displayed)
3. `nonce` (required) - a String value used to associate an OIDC client's session with an issued `id_token`, and to mitigate replay attacks; the value is passed through unmodified from authorization request to `id_token`; a sufficient entropy MUST be applied over the `nonce` values in order to prevent possible attackers from guessing them.
4. `acr_values` (optional) - a String value used to request a specific authentication method from Gluu's oxAuth component; it holds the id (name) of the custom authentication (Jython) script; in this case the id of the Passport custom script

Optionally, instead of composing the authorization URL manually, the following Java code snippet can be used for the same purpose.

```
      //Example Java code for generation of OIDC authorization request
    
   
        import com.google.common.collect.Lists;
        import org.xdi.oxauth.client.AuthorizationRequest;
        import org.xdi.oxauth.model.common.ResponseType;
        
        import java.util.Random;
        
        public class OpenIdGenerator {
        
            static String clientid = "your_client_id"; //your OIDC client id
            static String redirect_uri = "redirect_uri"; 
            static String host = "your_glue host";
            static String acr_valur = "acr_value"; 
        
        
            public static void main(String[] args) throws Exception {
                String nounce = String.valueOf(randInt(100000000, 999999999));
                AuthorizationRequest authorizationRequest = new AuthorizationRequest(Lists.newArrayList(ResponseType.CODE, ResponseType.ID_TOKEN)
                        , clientid
                        , Lists.newArrayList("openid", "profile")
                        , redirect_uri, String.valueOf(randInt(100000000, 999999999)));
                authorizationRequest.setRedirectUri(redirect_uri);
                authorizationRequest.setState("You state value"); //base64 of json {"salt":"<salt_value>","provider":"<idp_name>"}
                authorizationRequest.setAcrValues(Lists.newArrayList(acr_valur));
                String queryString = "https://" + host + "/oxauth/authorize?" + authorizationRequest.getQueryString();
                System.out.println(queryString);
            }
        
            public static int randInt(int min, int max) {
        
                // Usually this can be a field rather than a method variable
                Random rand = new Random();
        
                // nextInt is normally exclusive of the top value,
                // so add 1 to make it inclusive
                int randomNum = rand.nextInt((max - min) + 1) + min;
        
                return randomNum;
            }
        }
```
A finalized authorization url may look as shown below:

`https://example.gluu.org/oxauth/authorize?response_type=code+id_token&client_id=%40%215C0B.B148.7E63.326C%210001%21562E.F01E%210008%21664D.7760.0EC3.762D&scope=openid+profile&redirect_uri=https:%2F%2Flocalhost:8080&state=eyJwcm92aWRlciI6ImlkcDEifQ%3D%3D&nonce=S3M3R4nd0M&acr_values=passport`

## Implement discovery (“WAYF”)

The discovery refers to the process of "discovering" where to send the user for authentication (also known as: Where Are You From, or WAYF). There are many ways to perform discovery, but the following three methods are most commonly used in practice.

### Discovery based on supplied email address

Email-based discovery, or "identifier-first" login, relies on an email address to discover where to send an user for authentication. It can be implemented as follows:

1. Users are asked for an email address that is used normally for logging in their home IDP.
2. The domain name part of the email address is parsed and evaluated; the domain name part is a sub-string of the email address following the "@" character.
3. Checks if such an IDP is present into the `passport-saml-config.json` file.
4. If it is found, then a URL (that indicates the SAML authentication request) is composed passing the id of this IDP into the state parameter (as described in the 'Generate Authentication urls' section).
5. The user is redirected to the composed URL, triggering the Passport Inbound SAML scenario
6. The passport custom authentication script parses the `state` parameter, restores the id of the IDP for this user, searchrs its configuration into the local `passport-saml-config.json` file and prepares the final SAML request

`Landing page discovery`

If you do not have any concerns for publicly displaying sensitive information about your IDP partners, then you can present to users a landing page that displays the external IDPs you support. Moreover you can allow users to choose which IDP they want to be used for authentication purposes.

1. For setting up the "Landing page discovery", you can prepare the authorization URL for all the supported (listed) entries into the passport-saml-config.json file

2. While generating the authentication key for the final json, the name of every IDP will be the provider considering the state request parameter

3. Set the onclick handlers of buttons to redirect to URLs

### Subdomain / folder discovery

If you provide to your customers or partners, dedicated space in your domain, for instance `https://customer1.mydomain.com` or `https://mydomain.com/customer1`, then you can perform discovery in this way too. When a user tries to access any protected resources inside their territory, then you know where to send them for authentication as well.

## Troubleshooting tooltips

In case there are issues while executing the flow, please make sure that the next requirements are already met:

1. Make sure that the time is synchronized between all the machines that participate into the flow (NTP is the way to go). When clocks are out of sync, it's known to cause a hard to troubleshoot state of an "infinite loop" (non-ending redirection for a given set of pages).

2. Make sure that the `uid` and `mail` attributes (sent by the remote IDP) do not match any corresponding attributes of any other user entry that already exists in the Gluu server instance (where Passport-SAML script is running). By default, the OpenLDAP requires both of these attributes to stay unique considering each user entry.

3. Some IDPs may choose to encrypt assertions in their SAML responses in a way that the Passport module is not able to understand. In case of any such issues with the flow (especially the ones following the reception of SAML response from remote IDP by the passport module) try to disable the assertion encryption in IDP level in order to verify whether this is the cause of it (the response will still normally being passed over the encrypted channel via the SSL/TLS).

4. The passport module keeps its logs into the `/opt/gluu/node/passport/server/logs/` directory. These files can be investigated for error traces and clues and for further analysis.