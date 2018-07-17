### This fix can be installed into CE 3.1.3. Here is deployment procedure:
1. Add new properties to passport_social authN script:
```
key_store_file = /etc/certs/passport-rp.jks
key_store_password = secret
```
2. Deploy this [version](https://github.com/GluuFederation/oxAuth/blob/f557a0fabeb0702b7e8be801129dd33ce50924e0/Server/integrations/passport/PassportExternalAuthenticator.py) of the passport-social custom script.

3. Change in `/etc/gluu/conf/passport-config.json` <b>applicationEndpoint</b> to:
```
"applicationEndpoint": "https://<host-name>/oxauth/postlogin",
```
4. Update `/opt/gluu/node/passport/server/routes/index.js` with the contents of this [file](https://github.com/GluuFederation/gluu-passport/blob/3043ecfad4ef7d65537282402c0ea7d97930ba47/server/routes/index.js).

5. Restart passport service.