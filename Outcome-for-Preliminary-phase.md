##
> what we can embrace from okta

?

##
> allow customers to self-service registration of their external IDP for authentication to Gluu's customer facing apps (support/oxd/etc.).

It means certain users of, say, support portal would be capable of adding IDPs by their own.

It's a sort of administrative role

These people need to be able to onboard a new IDP via UI means exclusively (as our current low level tweaks don't apply)

## 
> Review/assess existing open issues

Done

##
> Contribute with ideas on how to solve the puzzle

We do in rocket

##
> Identify node.js strategies

- [OIDC](https://github.com/jaredhanson/passport-openidconnect)
- CAS: [appdevdesigns](https://github.com/appdevdesigns/passport-cas) or [sadne](https://github.com/sadne/passport-cas)

Already have some progress with OIDC integration