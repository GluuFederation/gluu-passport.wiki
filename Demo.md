# proxy-client

* Proxy-client is a demo application in node.js to test [**Passport Inbound SSO**](https://github.com/GluuFederation/gluu-passport/wiki/Passport-Inbound-SSO)

### Deployment instructions

1. Clone [project](https://github.com/GluuFederation/evolveip_demo) using git clone 
1. Register new native OIDC client in you Gluu Server with redirect uri _http://localhost:3000/profile_ and copy clientID and secret.
1. Edit **client-config.json** and update for your deployment.
1. Copy **passport-saml-config.json** which you used in setting up [**Passport Inbound SSO**](https://github.com/GluuFederation/gluu-passport/wiki/Passport-Inbound-SSO) 
1. Open unix shell, and `cd` to your project folder
1. Execute following commands:
``` 
    $ npm install
    $ node server.js
```

That's it to open demo, navigate in your browser to `http:localhost:3000`

### Demo video link 
https://youtu.be/ubhDgGU8C8s
