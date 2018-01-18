# **Inbound SAML authentication scenario using the Passport module**

## Overview

The Gluu Server can be configured to delegate user authentication to one or more external SAML IDPs. 

If only one external SAML IDP needs to be supported (a one-off integration), consider following the [SAML interception script](https://github.com/GluuFederation/oxAuth/tree/evolveip/Server/integrations/saml) instructions. 

If multiple external IDPs need to be supported, approach described in this paper is recommended. 

!!! Note
    Previous versions of Gluu relied on the Asimba SAML proxy to achieve inbound SAML. Asimba docs can be found [here](https://github.com/GluuFederation/docs-ce-prod/blob/3.1.1/3.1.1/source/authn-guide/inbound-saml-asimba.md). 

### About Passport  
Passport is an MIT licensed Express-based web application. We've modified it to call oxTrust APIs for its non-static configuration.

### User Provisioning
After authentication at an external IDP, both strategies mentioned above support just-in-time (JIT) user provisioning if there is no existing user record in Gluu. Once user information (attributes/claims) is obtained, it can be used by Gluu for SSO to applications.

## Instructions
The steps for configuring Gluu Server for inbound SAML scenario using Passport.js are as follows:

1. [Enable Passport module in Gluu](https://github.com/GluuFederation/gluu-passport/wiki/vagelis-3.1.2-inbound-saml-sso-docs#enable-passport-module-in-gluu)
2. [Configure trust relationships with external IDP(s)](https://github.com/GluuFederation/gluu-passport/wiki/vagelis-3.1.2-inbound-saml-sso-docs#configure-trust-relationships-with-external-idps)
3. [Testing the resulting setup](https://github.com/GluuFederation/gluu-passport/wiki/vagelis-3.1.2-inbound-saml-sso-docs#testing-the-resulting-setup)
4. [Implement IDP discovery ("WAYF")](https://github.com/GluuFederation/gluu-passport/wiki/vagelis-3.1.2-inbound-saml-sso-docs#implement-idp-discovery-wayf)
5. [Troubleshooting tooltips](https://github.com/GluuFederation/gluu-passport/wiki/vagelis-3.1.2-inbound-saml-sso-docs#troubleshooting-tooltips)

## Prerequisites
A Gluu Server CE 3.1.2 already installed with the Passport module enabled as well. 

## Sequence Diagram
![](https://github.com/GluuFederation/docs-ce-prod/blob/3.1.2/3.1.2/source/img/user-authn/passport/passport-sequence-diagram.png)
1. The user-agent (usually a web browser) requests one of the Gluu Server's endpoints' url after being redirected there by a remote party asking for release of user's personal data. The remote party has an option of pre-selecting remote IDP that must be used to authenticate the user by passing base64-encoded JSON object of specified format (described in details further in this paper) in `state` url query parameter of OpenID Connect authorization request. For example, the JSON object may take the following form: `{"salt":"<SALTVALUE>",provider":"<idp_name>"}`(base64-encoded)

2. As a session for the user doesn't exist in the Gluu Server yet, the user-agent is redirected to its oxAuth component for authentication, triggering the SAML Passport Authenticator script; depending on how it was called, the script either retrieves the target IDP's id from the `state` parameter, or just presents an IDP selection page to the user, waiting for him to select it

3. The script arranges a call to the Gluu Server's Passport module requesting a JWT token

4. The Passport module generates a JWT token and returns it back to the Gluu Server

5. The script constructs an URL which the Passport module will need in order the delegate user's authentication to the selected IDP

6. The script makes a request to the Gluu Server's Passport module including the JWT token, and initiates the authentication flow

7. The Passport module redirects the user to the specified external SAML IDP

8. After successful authentication user is redirected back to the Passport module, and their personal data is passed within SAML response to module's callback endpoint

9. The Passport module redirects user  back to the Passport's custom interception script submitting the user's attributes and access token to its `passportpostlogin.xhtml` page

10. The interception script verifies whether such user exists in Gluu's OpenLDAP server:
a. If the user exists then the user is logged into the system; in case some of their attributes are changed, they will be updated in existing user entry as well
b. If the user does not exist, the interception script will first create a new user entry in the Gluu OpenLDAP server's tree and then will log in the user into the system.

## **Enable Passport module in Gluu**

Make sure you have deployed Passport.js during installation of your Gluu Server.

Then follow the next steps:

1. Navigate to `Configuration `> `Manage Custom Scripts`;
2. In the `Person Authentication` tab, find and enable the `passport_saml` script;

![enable-passport](../img/user-authn/passport/enable_passport_01.png)

!!! Note
    This script is updated from time to time. We recommend confirming that the script included in your distribution of Gluu matches the most up

3. Substitute existing content in the "Script" field with the latest [SAML Passport Authenticator script](https://github.com/GluuFederation/oxAuth/blob/master/Server/integrations/saml-passport/SamlPassportAuthenticator.py). Change value in the "Level" which set both priority of this authentication method and its order in the list on this page.

4. Click the "Update" button at the bottom of the page.

![](https://github.com/GluuFederation/docs-ce-prod/blob/3.1.2/3.1.2/source/img/user-authn/passport/update_passport_02.png)

5. Navigate to `Configuration `>` Manage Authentication` > `Passport Authentication Method`

6. Select "Enabled" from `Passport Support` drop-down list and click the "Update" button

![](https://github.com/GluuFederation/docs-ce-prod/blob/3.1.2/3.1.2/source/img/user-authn/passport/passport_auth_method_03.png)

7. Once initial configuration is completed, restart the `passport` service by following the below instructions:

    7.1. Login to chroot container

    7.2. Stop the service: `service passport stop`

    7.3. Start the service: `service passport start`

> !!! NOTE: In case if Passport is not available as service you can also restart the Gluu Server's main service itself

## Configure trust relationships with External IDP(s)

### Register External IDP(s) with home IDP

In order to make Passport module aware of external IDPs you want to offer to your users as authentication options some basic information about them is required. By default Passport expects to find this configuration in `/etc/gluu/conf/passport-saml-config.json` file. Its contents are formatted as a JSON object and each additional IDP is introduced as a JSON object embedded into it as well. A sample configuration containing entries for two external IDPs is provided below. Once the file is updated, the `passport` service must be restarted in order to apply the changes and to trigger generation of new metadata files: `# service passport restart`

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
                        "additionalAuthorizeParams": "",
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
> !!! NOTE: All parameters listed in the configuration above must be included in the file for it to be validated by the Passport module. An empty string value can still be used when some of them are not actually needed for a specific external IDP, as in case of "additionalAuthorizeParams" parameter of `idp2` in the example.

Placeholder URLs like `https://idp.example.com` must be replaced with the URLs of corresponding actual remote IDPs. Meaning of each property is described in detail below:

* `entryPoint` - IDP's entry point, an endpoint's URL where a SAML request must be sent to
* `issuer` - A string specifying an `entityid` Passport's SP must use when communicating with this specific external IDP. In particular, it allows usage of different `entityid` values for each of registered IDPs. If not needed, the same `entityid` can be used in all entries in the file.
* `identifierFormat` - uri specifying name identifier's ("nameid's") format to request/expect from this remote IDP
* `authnRequestBinding` - If set to "HTTP-POST", then authentication request sent to `entryPoint` will use POST HTTP method (SAML's HTTP POST binding), otherwise defaults to HTTP method (HTTP Redirect binding)
* `additionalAuthorizeParams` - A dictionary of additional query parameters which can be added in order to 'authorize' requests
* `skipRequestCompression` - If set to "true", then the SAML request to this service provider will not be compressed.
* `logo_img` - A URL pointing to the IDP's logo used by the Gluu's Passport login page. Can be an empty string if not required
* `enable` - If set to "true", then this IDP is allowed to be used by users that try to get authenticated at this Gluu Server 
* `cert` - The IDP's PEM-encoded X.509 certificate with the `BEGIN CERTIFICATE` and `END CERTIFICATE` separator lines stripped and all line breaking characters (new line, carriage return, space etc) removed from it. Effectively this means a single base64-encoded string representing body of a certificate. Next command can be used to transform an existing X.509, PEM-encoded certificate into string of the required format: `# cat ~/your_cert.crt | grep -v '^---' | tr -d '\n'`
* `reverseMapping` - An embedded JSON object defining how the SAML attributes' names must be mapped to attributes that are used internally by the Passport module:
    * `email` - the user's email
    * `username` - the user's username (uid) 
    * `displayName` - a display name for the user
    * `id` - the user's userid
    * `name` - the user's full name
    * `givenName` - the user's first name
    * `familyName` - the user's last name

### Register Passport's SP with external IDPs

Your Passport server will generate its SAML SP's metadata for every IDP that is listed in its `passport-saml-config.json` file if it successfully validates configuration submitted there. After this is achieved the next step is to register its SP at all remote IDPs which you want to present as authentication options to your users, in order to create a trust relationships between each of them and the SP.

The metadata are published as URLs similar to this `https://<hostname>/passport/auth/meta/idp/<IDP-id-from-passport-saml-config>` format. It can also be found under `/opt/gluu/node/passport/server/idp-metadata` directory within Gluu's chroot container, copied to your local machine and then uploaded to remote IDPs.

The actual process of creating the trusts will differ across IDP implementations. For example, for cases when a remote IDP is represented by another Gluu Server CE instance, please consult the relevant [documentation page](https://gluu.org/docs/ce/3.1.2/admin-guide/saml/#create-a-trust-relationship) for more details. In case of other SAML IDP implementations you'll need to consult their corresponding documentation.

> !!! NOTE: When registering Passport server's SP to every remote IDP, you must ensure that at least `username` and `email` attributes will be provided by them for each user

## Testing the resulting setup

A simple test for any Passport authentication scenario can be done by composing an OpenID Connect authorization request URL which will triggering the corresponding custom interception script used by Passport in your Gluu Server. For Passport-SAML scenarios, the Gluu team proudly presents the "Proxy-client" Demo app which is described below in this section.

Special composition of the `state` URL query parameter allows any OpenID Connect-enabled applications to enforce which IDP will be used for user's authentication by pre-selecting it in advance.

### Testing with the Demo app

The `Proxy-client` demo application relies on the `Node.js` framework and has been developed by Gluu team to provide an easy way for implementers to test the Inbound SAML scenario powered by the Passport module. The project requires the latest version of `Node.js` to be installed on the machine where the app will be running.

For the sake of simplicity we recommend approach that re-uses `Node.js` setup at the core of your Gluu Server's Passport module itself to run the Demo app. Optionally, a separate machine could be used to host it to achieve closer similarity with real-world scenarios.

Follow guidelines below to install the Demo app at your Gluu Server host. Configuration steps are separated in two mandatory parts: web UI phase and console phase.

#### Web UI configuration steps:

1. Log in to oxTrust web UI of the Gluu Server with Passport module as administrator user
2. At the "OpenID Connect -> Clients" page register a new OIDC client to your Gluu Server; the following properties **must** be set as specified below:
    * "Redirect login uri" contains the `http://passport-saml-demo-app.gluu.org:3000/profile/` URI
    * "Grant types" contains `authorization_code` and `implicit` values
    * "Response types" contains `code` and `id_token` values
    * "Scopes" must contain `openid`, `email`, `user_name` and `profile` values
    * "Client secret" must not be empty

#### Console configuration steps:

1. Connect to the Gluu Server with Passport module via SSH
2. Login to its chroot container: `# service gluu-server-3.1.2 login`
3. Ensure that incoming connections to TCP port 3000 are allowed to reach applications running on this machine
4. Download [project's file](https://github.com/GluuFederation/Inbound-SAML-Demo) manually and upload them to this machine, or clone the project using `git`: `# git clone https://github.com/GluuFederation/Inbound-SAML-Demo`
5. Move the downloaded files into "node" user home directory: `# cp -R ./Inbound-SAML-Demo /home/node/`
6. Ensure correct permissions are set for the directory: `# chown -R node:node /home/node/Inbound-SAML-Demo/`
7. Switch to "node" user: `# su - node`
8. Copy your already finalized `passport-saml-config.json` file which was used during [registering external IDPs for Passport Inbound SSO stage](https://github.com/GluuFederation/gluu-passport/wiki/vagelis-3.1.2-inbound-saml-sso-docs#configure-trust-relationships-with-external-idps) into app's directory: `$ cp /etc/gluu/conf/passport-saml-config.json ~/Inbound-SAML-Demo/`
9. Edit `~/Inbound-SAML-Demo/client-config.json` file and provide proper values for the `ClientID` (the `inum` attribute found in client's properties after it has been registered to Gluu Server), `clientSecret`, and `hostname` (FQDN of this Gluu Server instance) properties
10. Initialize the Demo app by running next commands:
    * `$ cd ~/Inbound-SAML-Demo/`
    * `$ npm install`
11. Run the application: `$ node server.js` You can stop the server by hitting `Ctrl`+`C` key combo

> !!! NOTE: Starting the server as described above will effectively render this SSH session unusable while allowing to observe a useful debug output it will redirect to stdout. Consider starting another SSH session in a separate console window to be able to modify different parts of configuration and study other logs at the same time.

> !!! WARNING: The Demo application is a simplistic web application developed with a sole purpose of showcasing Passport-SAML authentication strategy in Gluu Server CE. Leaving any application of such kind running on mission critical servers for prolonged period of time potentially leads to a security breach and is strongly discouraged! 

#### The actual test's steps:

1. Add mapping entry pointing "passport-saml-demo-app.gluu.org" name to ip address of the Gluu Server where you have Demo app installed to "hosts" file of Operating System where your browser runs. For *nix based OSes the usual location of the file is at `/etc/hosts`.
2. Open a web browser at the machine where mapping was created on the previous step and navigate to `http://passport-saml-demo-app.gluu.org:3000`.
3. Select one of the IDPs displayed on the page in order to initiate the test flow. Eventually you should be redirected to the chosen IDP following the Inbound SAML flow
![](https://github.com/GluuFederation/Inbound-SAML-Demo/raw/master/images/demo_1.png)
4. After logging in at the IDP, you'll be redirected back to your Gluu Server instance where you might be asked to authorize release of your personal data to the Demo app 
![](https://github.com/GluuFederation/Inbound-SAML-Demo/raw/master/images/demo_2.png)
5. After giving your consent to release requested claims you'll be sent back to the Demo app with an authorization code which is needed for retrieving your personal data
6. The application will display retrieved claims on its "/profile" page 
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

## Implement IDP discovery (“WAYF”)

IDP Discovery term refers to process of finding out which exact IDP a user must be sent to for authentication (also known as: "Where Are You From", or WAYF). There are many ways to achieve this, but the following three methods are most commonly used in practice.

### Discovery based on supplied email address

Email-based discovery, or "identifier-first" login, relies on an email address to discover where to send an user for authentication. It can be implemented as follows:

1. Users are asked for an email address which they usually use for logging in their home IDP.
2. The domain name part of the email address is parsed and evaluated; the domain name part is a sub-string of the email address following the "@" character.
3. Check if such IDP is allowed to be used with this application is done. The list of allowed IDPs will usually be derived from IDP entries in `passport-saml-config.json` file of target Gluu Server.
4. If it is found, then an OpenID Connect authorization request is composed passing with id of this IDP passed via the `state` parameter (as described in the 'Generation of suitable authorization urls' previous section).
5. The user is redirected to the composed URL, triggering the Passport Inbound SAML scenario
6. The Passport's custom authentication script parses the `state` parameter, recovers id of the IDP chosen for this user, searches its configuration stored in `passport-saml-config.json` file locally, prepares SAML request for designated IDP and redirects user there

### Landing page discovery

If you do not mind exposing list of your external IDP partners, you can opt for allowing your users to choose which IDP suites their needs best by displaying list of all IDPs you've established trusts with. Gluu provides a basic IDP selection capabilities inbuilt to its standard authentication method's selection page shipped with its Passport module as well, which is displayed in case no IDP's id was sent in `state` parameter during flows powered by Passport module.

1. A Landing page listing all trusted IDPs can be presented to unauthenticated users trying to get access to a protected resource. Page then prepares OpenID Connect authorization request to Gluu Server instance requesting for Passport-SAML authentication method and sending id of selected remote IDP encoded into `state` parameter of the request. The list of allowed IDPs will usually be derived from IDP entries in `passport-saml-config.json` file of target Gluu Server.

2. The Passport's custom authentication script parses the `state` parameter, recovers id of the IDP chosen for this user, searches its configuration stored in `passport-saml-config.json` file locally, prepares SAML request for designated IDP and redirects user there.

###  Discovery based on sub-domain or sub-directory

If you provide a dedicated sub-domain or sub-path namespace to your customers or partners (urls like `https://customer1.mydomain.com` or `https://mydomain.com/customer1` illustrate this approach), then you can perform discovery based on this factor as well. When an unauthenticated user tries to access any protected resources related to those dedicated namespaces, an appropriate IDP related to it can be looked up in a configuration file and its id encoded into `state` parameter before redirecting the user to Gluu Server providing Passport-SAML authentication strategy.

## Troubleshooting tooltips

In case there are issues during the Passport-SAML flow next suggestions should be considered before asking for help at Gluu Support Boards:

1. Make sure that the system clocks are synchronized between all the machines that participate in the flow (NTP is the way to go). When clocks are out of sync, it's known to cause a hard to troubleshoot state of an "infinite loop" (non-ending redirection across a given set of pages).

2. Make sure that the `uid` and `mail` attributes sent by a remote IDP do not match any corresponding attributes of any other user entry that already exists in the Gluu Server instance where Passport-SAML script is running, otherwise auto-enrolment will fail. By default, the OpenLDAP requires both of these attributes to stay unique for each user entry.

3. Some IDPs may choose to encrypt assertions in their SAML responses in a way that the Passport module is not able to understand. In case of any issues with the flow (especially the ones following the reception of SAML response from remote IDP by the Passport module) try to disable assertions' encryption at involved IDP in order to verify whether this is the cause of it (the response will still normally being passed over the encrypted channel via the SSL/TLS providing strong enough security).

4. The Passport module keeps its logs in the `/opt/gluu/node/passport/server/logs/` directory. These files can be very useful source of clues about what is going on deeper under the hood, as well as oxAuth's own log files, `oxauth.log` and `oxauth_script.log` in particular. When creating a support ticket please provide all related logs' entries you've managed to discover to speed up the resolution process.
