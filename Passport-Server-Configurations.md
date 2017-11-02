#### Passport Server Configurations
		
For saml based authentication with passport. We need to enable saml by following steps:

```sh 
su - node
export PATH=$PATH:/opt/node/bin
cd /opt/gluu/node/passport
npm install passport-saml --save

```
		
In file /opt/gluu/node/passport/server/app.js add configs for saml.
```javascript

global.saml_config = require('/etc/gluu/conf/passport-saml-config.json')
```

In file /opt/gluu/node/passport/server/routes/index.js add the route for saml.

```javascript
var passportSAML = require('../auth/saml').passport;
var fs = require('fs');
```

```javascript
//===================saml ==================== 
var entitiesJSON = global.saml_config;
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
  //add this line in 
  SamlStrategy.setCredentials();
```

Put saml strategy file name `saml.js` from gluu-passport [repo](https://github.com/GluuFederation/gluu-passport/blob/version_3.1.1/server/auth/saml.js) on path `/opt/gluu/node/passport/server/auth/`

### Important fix
next we need to cutomise passportpostlogin.xml to use this project with 3.1.1 this will be fix in next version of gluu
> copy [passportpostlogin.xhtml](https://github.com/GluuFederation/oxAuth/blob/evolveip/Server/src/main/webapp/auth/passport/passportpostlogin.xhtml) from link and paste to `opt/gluu/jetty/oxauth/custom/pages/auth/passport` (you need to create missing directories(/auth/passport))


Now restart passport service. 

```sh 
service passport stop
service passport start
```