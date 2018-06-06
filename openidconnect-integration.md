## Steps to add an OIDC provider

This is a summary of steps made so far but no success yet... need help to see what's wrong

### install the module

``` 
service gluu-server-3.1.3 login
cd /opt/gluu/node/passport/
export PATH=$PATH:/opt/node/bin
npm install passport-openidconnect --save
```

### patch oxauth.war

```
cd ~
mkdir auth
cd auth
mkdir passport
cd passport
mkdir img
```

create a dummy image called mypartner.png and put it in img folder. 
create a copy of passportlogin.xhtml one level up (that is ~/auth/passport) and add one condition (e.g. `provider.match("mypartner")` ) in the if statement of idp_redirect javascript function

update war

```
jar -uf /opt/gluu/jetty/oxauth/webapps/oxauth.war auth/passport/img/mypartner.png
jar -uf /opt/gluu/jetty/oxauth/webapps/oxauth.war auth/passport/passportlogin.xhtml
```

restart oxauth

### Create an OIDC client

I used a separate gluu server for this. I used this configs in oxtrust ui form:

```
client name: *any of your choosing*
application type: native
pre-authorization: false
persist client authorizations: true
subject type: pairwise
jws algorithm ID token: rs256
authentication method for token endpoint: client_secret_post
require auth time: false
scopes: openid, profile, user_name, email
grant types: authorization_code
logout session required: false
response types: code
redirect login uri: https://<host-name>/passport/auth/mypartner/callback
```

### Supply client details in oxtrust

In the gluu installation where passport is running, added a strategy called "mypartner" with the ID/secret of previously created client

### Add strategy file

I created a mypartner.js file with this content (inspired on example found [here](https://github.com/jaredhanson/passport-openidconnect/issues/5) and [here](http://grean.com/easyid/nodejs/oidc/2017/02/14/node-and-easyid.html)):
```
var logger = require("../utils/logger");
var passport = require('passport');
var MyPartnerOIDCStrategy = require('passport-openidconnect').Strategy;

var setCredentials = function(credentials) {
    var callbackURL = global.applicationHost.concat("/passport/auth/mypartner/callback");
    passport.use(new MyPartnerOIDCStrategy({
			issuer: 'https://cred3.gluu.org',
			authorizationURL: 'https://cred3.gluu.org/oxauth/restv1/authorize',
			tokenURL: 'https://cred3.gluu.org/oxauth/restv1/token',
			userInfoURL: 'https://cred3.gluu.org/oxauth/restv1/userinfo',
			clientID: credentials.clientID,
			clientSecret: credentials.clientSecret,
            callbackURL: callbackURL
        },
        //function(iss, sub, profile, accessToken, refreshToken, done) {
		function(iss, sub, profile, jwtClaims, accessToken, refreshToken, params, done) {
			logger.log('info', 'profile' + JSON.stringify(profile))
            var userProfile = {
                id: profile.id,
                name: profile.displayName || profile.username,
                username: profile.username || profile.id,
                email: profile._json.email || "",
                givenName: profile.first_name || "",
                familyName: profile.last_name || "",
                provider: profile.provider,
                accessToken: accessToken
            };
            return done(null, userProfile);
        }
    ));
};

module.exports = {
    passport: passport,
    setCredentials: setCredentials
};
```

### Update miscelanous stuff

At /opt/gluu/node/passport/server/routes/index.js add the route:

```
//=== openid ===
router.get('/auth/mypartner/callback',
    passportOIDCPartner.authenticate('openidconnect', {
        failureRedirect: '/passport/login'
    }),
    callbackResponse);

router.get('/auth/mypartner/:token',
    validateToken,
    passportOIDCPartner.authenticate('openidconnect'));
``` 

At /opt/gluu/node/passport/server/configureStrategies.js add a block in the outer if this way:
```
	//PartnerStrategy
        if (data.passportStrategies.mypartner) {
            logger.log('info', 'MyPartner Strategy details received');
            PartnerStrategy.setCredentials(data.passportStrategies.mypartner);
        }
```

### Try it

Associate oxTrust with passport_social acr

restart passport

Try to login, Click on the new strategy (right hand)

I am taken to the login page of the external OP (cred3 in this example), I provide username/pwd, it lets me pass, and the redirect URI is requested this way by the browser

```
https://.../passport/auth/mypartner/callback?code=...&scope=openid&session_id=...&state=...
```

That is, it gets the code (of OIDC code flow) but internally (passport code) isn't doing the "get tokens by code" and subsequent steps to get the user info... 

I am just bounced to the "?failure=Go back and register!" login page, which means it is taking the *failureRedirect* way instead of the *callbackResponse* in the route added.

:headbang: