## Necessary improvements for inbound identity

- automate how discovery happens.

- saml is idp name, whats the equivalent for Google or Facebook?

- how to signal which inbound identity to support? (SAML, OAuth, OpenID Connect, CAS).

- which strategy? added to the state parameter.. then pass extra info. Take the JSON and add a top level strategy to it, then the app is signaling the strategy, then whatever extra information that strategy enables you to pass.

## Alex's suggestions

### General enhancements

1. Would be nice to shift from our somewhat unconditional usage of "state" parameter to pass IDP's id to the script to our just added (3.1.2) [custom authz request parameters functionality](https://github.com/GluuFederation/oxAuth/issues/647). The custom parameter it will be using must already exist OOTB. It also could be added as an additional feature, while keeping "state" parameter approach, just in case some implementers may prefer using parameter defined by spec instead of vendor-dependent approach.

### Changes needed for compliance with USG and other customers' existing setup using old Asimba/SAML script

1. At least USG employs "map_all_attr" mode of Asimba script operation which allows them to retrieve almost all of possible (defined at this specific instance) attributes from SAML response without need to set any attribute mappings for specific IDPs. I.e. it works like "catch everything" rule, by auto-generating a mapping array for all attributes found in Gluu's LDAP directory. In current Passport.js code we use hardcoded mappings which only cover a limited set of attributes. To achieve USG's requirements they would need to create an enormous hardcoded mapping array, and manage entries in it manually

2. Current implementation of mapping in config file used by Passport.js code won't scale well. As it Move mappings into separate file, mapping profiles, profiles then assigned to idps The could be 2 approaches to this problem
    * 
    * Move any kind of complex mappings actions out of Passport's code and back to the Jython code. Passport will do the most basic processing work on parsing the SAML response, then will either pass some kind of xml or json with its contents, or will extract all relevant identity items from it (attributes, issuer's id, timestamps etc) and pass only them, yet still in "raw" state (without resolving any SAML names in this blob). The rest of the work will do the Jython script itself (a lot of old code from Asimba script to reuse here). Pros: it gives us better control over attribute mappings and transformation, without investing too much into writing Node.js code; Cons: it takes our Passport-SAML script even further away from the Passport-Social one, breaking the core design principle it seems to follow (i.e. Passport does all the "dirty", low-level work specific to a specific auth strategy, and Jython scrypt is some general-purpose "high-level" code that takes an extracted set of attribute from Passport and just creates/updates/logins user)


That as well can be seen as general enhancement and also have strong synergy with problem described in previous item.

3. Ensure all attributes are sent by Passport.


