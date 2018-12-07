In passport-config.json, add property to file as shown [here](https://github.com/GluuFederation/community-edition-setup/commit/7e3d75de9dcc3faf4528c23af051b6b6d5275545)

In passport-saml-config.json replace value of `additionalAuthorizeParams` as shown [here](
https://github.com/GluuFederation/community-edition-setup/commit/56111314755b91c24d58700e56a529b058f394d6)

Add file passport-inbound-idp-initiated.json in /etc/gluu/conf, as the following: https://github.com/GluuFederation/community-edition-setup/blob/version_3.1.5/templates/passport-inbound-idp-initiated.json

Update/Replace /opt/gluu/node/passport using tgz at https://ox.gluu.org/npm/passport/

Update custom scripts contents: `passport_saml` and `passport_social`

The init script of passport was also updated

Optional:
In both custom scripts `passport_saml` and `passport_social` the property behaviour was removed
