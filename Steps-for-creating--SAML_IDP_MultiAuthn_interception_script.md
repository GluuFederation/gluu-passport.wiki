###  Configuration stepts for IDP MultiAuthn interception script strategy.

1. Navigate to `Configuration` > `Manage Custom Scripts`>`Person Authentication` tab.
1. Click on `Add custom script configuration` at the end of the page.![Add-Custom-script](https://github.com/GluuFederation/gluu-passport/blob/master/img/passport/auth-update.png)
1. Fill following details
    1. **`name`** -> `passportsaml`
    1. **`Description`** -> `saml strategy for multiple idp authentication via passport`
    1. **`Programming Language`** ->  `Paython`
    1. **`Location Type`** -> `Location Type`
    1. **`Usage type`** -> `Web`
    1. **`Script`** -> copy script for following oxAuth's git repo [link](https://raw.githubusercontent.com/GluuFederation/oxAuth/evolveip/Server/integrations/idp/IdpMultiAuthnExternalAuthenticator.py)
    1. click on **Add custom property** to add custome attributes 
    1. create properties following 2 properties 
        1. **`generic_remote_attributes_list`** -> `username, email, name, name, givenName, familyName, provider`
        1. **`generic_local_attributes_list`** -> `uid, mail, cn, displayName, givenName, sn, provider`
    1. click on **enabled**  checkbox to set strategy enable
1. Click on **`update`** at bottom of the page to add and sync scripts with database and server.
1. Click on `Passport Authentication Method` tab and `Passport Support` to enabled.![enable-authentication](https://github.com/GluuFederation/gluu-passport/blob/master/img/passport/enable-authentication.png)
!!! Warning
	Strategies names and field names are case sensitive.

