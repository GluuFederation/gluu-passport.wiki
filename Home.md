## Necessary improvements for inbound identity

- automate how discovery happens.

- saml is idp name, whats the equivalent for Google or Facebook?

- how to signal which inbound identity to support? (SAML, OAuth, OpenID Connect, CAS).

- which strategy? added to the state parameter.. then pass extra info. Take the JSON and add a top level strategy to it, then the app is signaling the strategy, then whatever extra information that strategy enables you to pass.

