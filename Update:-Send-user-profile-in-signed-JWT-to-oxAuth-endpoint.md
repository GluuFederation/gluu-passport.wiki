### This fix can be installed into CE 3.1.3. Here is deployment procedure:
1. Add new properties to passport_social authN script:
```
key_store_file = /etc/certs/passport-rp.jks
key_store_password = secret
```
2. Deploy updated [script](https://github.com/GluuFederation/oxAuth/blob/version_3.1.4/Server/integrations/passport/PassportExternalAuthenticator.py) from 3.1.4.
3. Change in `/etc/gluu/conf/passport-config.json` <b>applicationEndpoint</b> to:
```
"applicationEndpoint": "https://<host-name>/oxauth/postlogin",
```
4. Update `/opt/gluu/node/passport/server/routes/index.js` from 3.1.4 [file](https://github.com/GluuFederation/gluu-passport/blob/version_3.1.4/server/routes/index.js).

5. Restart passport service.