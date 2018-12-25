## Main objective

Deliver an integral solution for inbound identity capable of dealing not only with SAML IDPs and social sites but with OpenID Connect ~~(and CAS?...)~~

## Areas of work

From my view point, there are 4 big problems to tackle (may have overlaps):
* IDP onboarding (ie. the process of "adding" an external IDP to a Gluu installation).
* Attribute mapping
* Flow implementation
* Discovery (WAYF) automation

## Guiding principles
Things we may not lose from sight when designing/developing the improvements:

- A very important goal is to make it **easy** for organizations to support inbound identity. We should:

  - Offer a more agile setup by minimizing the amount of boring manual steps required (like editing files, doing restarts, etc.)
  - Make the configuration processes less error prone and more pleasant (e.g by offering UI forms to fill/choose values instead of low-level tweaks) 
  - Suggest/infer/guess parameter values if possible

- Avoid repetition - seems obvious. As an example, why are `passport_saml` and `passport_social` custom scripts identical?. *Now with the addition of IDP initiated authn, they are not the same any more*

- Avoid hardcoding as much as possible. For instance this practice made adding an attribute a burdensome task, see [this ticket](https://support.gluu.org/5354/)

- Strive for preserving backwards compatibility. If incompatibilities arise, clearly document the migration process (hopefully an easy one) or even supply means to automate such

- Offer customers a hopefully effortless transition from Asimba to passport inbound saml

- Ensure the overall strategy scales well (dozens of IDPs handled?)

## Phases & Tasks

### Preliminary phase

> conclusion/outcome of this phase [here](Outcome-for-Preliminary-phase)

Some time to explore and learn. A period of time to fill some gaps we may have in terms of background and concepts. Also here we can:

- Invest some time to see how others are solving this problem. Examples: Okta and Google

- Identify typical and non-typical use cases for inbound identity. At Gluu we already have one: allow customers to self-service registration of their external IDP for authentication to Gluu's customer facing apps (support/oxd/etc.). 

- Review/assess existing open issues related to passport.

- Identify pros/cons of our current implementation. Contrast.

- Contribute with ideas on how to solve the puzzle. Alex wrote some inspiring [ones](Older-Alex-contribs#alexs-suggestions) already.

- Identify node.js strategies for openid connect ~~(and cas?)~~


### Design phase

From comments and ideas derived in previous phase, we must determine specifically how to handle IDP onboarding and Attribute mapping for each flavour (saml, openid, social, ...). Also if flows need to be adjustmented

Example of decisions to make:

- clientID/secrets associated to social stuff are stored at `ou=oxpassport,ou=configuration,inum=blah...,ou=appliances,o=gluu`. Should we move contents of `passport-saml-config.json` to LDAP?. How about openid or cas configs? If using LDAP, what changes are needed in schema for `oxPassportConfiguration` class?

- Should we move the passport config endpoint (/identity/restv1/passport/config) out of oxtrust?. In a realistic environment passport should not require this dependency...

- Where/how attribute mapping happens
   - Should the mapping be applied at passport or entirely at oxAuth (cust script)? Should we write some oxCore module to abstract out most of complexity away from Jython code then?
   - Should we implement a user-assisted mapping (eg. providing admins a way to check the generated mapping and allow them to do edition)?
   
- User enrollment behavior

   Currently the user is added to local LDAP. If already existing, his attributes are updated. Should we go any further here (e.g. adding it to a group)?

- Testing

   How are we handling this? What are the most representative scenarios to test? Is there a way to cut down the amount of effort/time needed to see this running? Can we automate something here?
   
### Targeting 3.1.4

**Note:**
For this milestone we are fixing issues derived from customer findings and other things that may arise as long as they don't require **major** changes

For this milestone we will work on:

- ~~Add whatever [Gluu Casa](https://github.com/GluuFederation/cred-manager/issues/23) requires for integration~~
- Already open issues targeted at 3.1.4 
- ~~Modify passport so metadata is generated on the fly (no restarts)~~
- ~~Rework the passport_saml and social scripts (some amateur coding there)~~ 
- ~~Update oxAuth custom pages that support inbound identity (e.g. embrace the "newer" design for cases like [this](https://raw.githubusercontent.com/jgomer2001/testing/master/ui_post_login_form.png) )~~
- ~~Enhance logging (passport, cust script, etc.)~~
- ~~Add the openid connect strategy to passport app~~
- ~~Write, update, polish docs~~

Also, if applicable we can:

- ~~Update the passport demo app if required~~
   
### Targeting 3.1.5

- ~~Add support for IDP-initiated inbound authentication~~ May need work per customers request 
- ~~Update docs wrt to latest additions~~
- Logging enhancements: ~~[#47](https://github.com/GluuFederation/gluu-passport/issues/47), [#48](https://github.com/GluuFederation/gluu-passport/issues/48)~~
- Smooth out the startup process of passport: ~~[#49](https://github.com/GluuFederation/gluu-passport/issues/49), [#51](https://github.com/GluuFederation/gluu-passport/issues/51)~~
- ~~miscelaneous [#52](https://github.com/GluuFederation/gluu-passport/issues/52), [#53](https://github.com/GluuFederation/gluu-passport/issues/53), [#54](https://github.com/GluuFederation/gluu-passport/issues/54), [oxAuth#948](https://github.com/GluuFederation/oxAuth/issues/948)~~

### Targeting 4.0

**Note:**
In this milestone we'll include all stuff derived from [design decisions](#design-phase) as well as:

- Implement a mechanism to add an IDP based on an already onboarded IDP (duplicate a config)  
- Sketch (mock-like) the most relevant UI forms we'll need. 
- Expose APIs (where useful) out of the solution built so far
- Write, update, polish docs once more

Also, if still applicable we can:
- Update/enhance the passport demo app if required (ideas: currently runs on plain http, does not have logout...)

### Targeting > 4.0.0

- Implement mechanisms for discovery automation. As of this writing (Aug 2018) the user chooses the IDP explicitly (as in the passport demo app) or sends the provider to choose encoded in a custom authz request param.

- Implement attributes values transformation (which is complementary to attribute mapping)
