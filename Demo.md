# proxy-client


* Proxy-client is the demo application in node.js to test [**Passport Inbound SSO**](https://github.com/GluuFederation/gluu-passport/wiki/Passport-Inbound-SSO) 


>It is very easy to run. You just require latest node-js installed on your machine 


### Steps

1. Clone [project](https://github.com/GluuFederation/evolveip_demo) using git clone 
1. Register new native OIDC client in you Gluu Server with redirect uri _http://localhost:3000/profile_ and copy clientID and secret.
1. Open **client-config.json** and file details like openid ClientID Client Secret and hostname
1. Copy **passport-saml-config.json** which you used in setting up [**Passport Inbound SSO**](https://github.com/GluuFederation/gluu-passport/wiki/Passport-Inbound-SSO) 
1. Open terminal navigate to project directory
1. Execute following commands 
    1. `npm install`
    1.  `node server.js`
1. That's it to open demo, navigate in your browser to http:localhost:3000

### Demo video link 
https://youtu.be/ubhDgGU8C8s
