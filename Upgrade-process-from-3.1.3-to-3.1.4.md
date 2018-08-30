- update oxauth and oxtrust

- Update/Replace `/opt/gluu/node/passport` using tgz at https://ox.gluu.org/npm/passport/

- Update custom scripts:
  - `passport_social` should update script contents (oxScript) and add a configuration property: `behaviour=social`, also this couple: `key_store_file=/etc/certs/passport-rp.jks`, `key_store_password=secret`
  - `passport_saml` should update script contents (oxScript) and add a configuration property: `behaviour=saml`. Also the `key_store_file=/etc/certs/passport-rp.jks`, `key_store_password=secret`
<!--
- install `passport-openidconnect` module: runuser -l node -c "cd /opt/gluu/node/passport/&&PATH=$PATH:/opt/node/bin npm install passport-openidconnect --save"-->

- Integration of SAML providers must adjust their apps if they are passing an IDP value via `state` parameter in authorization request. [Here](https://github.com/GluuFederation/docs-ce-prod/blob/3.1.4/3.1.4/source/authn-guide/passport.md#preselecting-an-external-provider) is how it should work now.

- (Optional) In /etc/gluu/conf/passport-config.json add a property "logLevel", example:

   `"logLevel": "info",`
   
- restart passport