
|acr|provider type|default flow|default + request for email|default + email linking|preselecting provider|idp-initiated|
|-|-|-|-|-|-|-|
|passport-saml|IDP|SUCCESS|SUCCESS|SUCCESS|||
|passport-social|oauth provider|||||NA|
|passport-social|oidc provider - straight||-|-|-|NA|
|passport-social|oidc provider - with oxd||-|-|-|NA|

Notes:

`NA`: not applicable

`-` : not necessary (redundant)


```

[20[2020-06-27 22:30:08] ============================================================================
[2020-06-27 22:30:08] Setting up environment....
[2020-06-27 22:30:08] PASSPORT_HOST=chris.gluuthree.org
[2020-06-27 22:30:08] PROVIDER_HOST=chris.gluutwo.org
[2020-06-27 22:30:08] CLIENT_HOST=chris.testingenv.org
[2020-06-27 22:30:08] API_CLIENT_ID=59376804-e84b-411a-9492-653d14e52c24
[2020-06-27 22:30:08] API_CLIENT_SECRET=Test123$
[2020-06-27 22:30:08] ============================================================================
[2020-06-27 22:30:08] Creating test user on chris.gluutwo.org...
[2020-06-27 22:30:10] User created with success via API...
[2020-06-27 22:30:10] ============================================================================
[2020-06-27 22:30:10] 
[2020-06-27 22:30:10] STARTING: PASSPORT-SAML-DEFAULT
[2020-06-27 22:30:10] 
[2020-06-27 22:30:10] ============================================================================
[2020-06-27 22:30:10] 
[2020-06-27 22:30:10] - Provider type: IDP
[2020-06-27 22:30:10] - Type: passport-saml
[2020-06-27 22:30:10] - Flow: default
[2020-06-27 22:30:10] - Passport Provider ID: saml-only-1
[2020-06-27 22:30:10] TODO: Creating Trust Relation on chris.gluutwo.org automatically
[2020-06-27 22:30:10] 
[2020-06-27 22:30:10] - User data:
[2020-06-27 22:30:10] USER_NAME: johndoe22
[2020-06-27 22:30:10] USER_PASSWORD: test123
[2020-06-27 22:30:10] USER_MAIL: johndoe22@test.ocom
[2020-06-27 22:30:10] USER_GIVEN: john
[2020-06-27 22:30:10] USER_SUR: doe
[2020-06-27 22:30:10] 
[2020-06-27 22:30:10] ----------------------------------------------------------------------------
[2020-06-27 22:30:10] RUNNING BLACKBOX BDT TESTS:
[2020-06-27 22:30:10] ----------------------------------------------------------------------------
[2020-06-27 22:30:10] 
[2020-06-27 22:30:11] Feature: accessing protected content # tests/behaver/features/protected-content.feature:1
[2020-06-27 22:30:16] 
[2020-06-27 22:30:16]   Scenario: Not authenticated user access protected content  # tests/behaver/features/protected-content.feature:3
[2020-06-27 22:30:16]     Given that user exists in provider                       # tests/behaver/features/steps/protected-content.py:30
[2020-06-27 22:30:16] 
[2020-06-27 22:30:16]     When user tries to access protected content page         # tests/behaver/features/steps/protected-content.py:131
[2020-06-27 22:30:23] 
[2020-06-27 22:30:23]     Then user should be redirected to login page             # tests/behaver/features/steps/protected-content.py:140
[2020-06-27 22:30:27] 
[2020-06-27 22:30:35] 
[2020-06-27 22:30:35]   Scenario: Authenticated user access protected content  # tests/behaver/features/protected-content.feature:9
[2020-06-27 22:30:35]     Given that user exists in provider                   # tests/behaver/features/steps/protected-content.py:30
[2020-06-27 22:30:35] 
[2020-06-27 22:30:35]     And user is authenticated                            # tests/behaver/features/steps/protected-content.py:35
[2020-06-27 22:30:59] 
[2020-06-27 22:30:59]     When user tries to access protected content page     # tests/behaver/features/steps/protected-content.py:131
[2020-06-27 22:31:04] 
[2020-06-27 22:31:04]     Then user should access protected content            # tests/behaver/features/steps/protected-content.py:155
[2020-06-27 22:31:04] 
[2020-06-27 22:31:06] 
[2020-06-27 22:31:06] 1 feature passed, 0 failed, 0 skipped
[2020-06-27 22:31:06] 2 scenarios passed, 0 failed, 0 skipped
[2020-06-27 22:31:06] 7 steps passed, 0 failed, 0 skipped, 0 undefined
[2020-06-27 22:31:06] Took 0m40.267s
[2020-06-27 22:31:06] 
[2020-06-27 22:31:06] ----------------------------------------------------------------------------
[2020-06-27 22:31:06] 
[2020-06-27 22:31:06] BLACKBOX BDT TESTS FINISHED FOR TEST CASE: PASSPORT-SAML-DEFAULT
[2020-06-27 22:31:06] ============================================================================
[2020-06-27 22:31:06] Deleting test users on chris.gluutwo.org...
[2020-06-27 22:31:07] User deleted from idp/oidc provider via API.
[2020-06-27 22:31:07] Creating test user on chris.gluutwo.org...
[2020-06-27 22:31:10] User created with success via API...
[2020-06-27 22:31:10] ============================================================================
[2020-06-27 22:31:10] 
[2020-06-27 22:31:10] STARTING: PASSPORT-SAML-DEFAULT-EMAILREQ
[2020-06-27 22:31:10] 
[2020-06-27 22:31:10] ============================================================================
[2020-06-27 22:31:10] 
[2020-06-27 22:31:10] - Provider type: IDP
[2020-06-27 22:31:10] - Type: passport-saml
[2020-06-27 22:31:10] - Flow: default emailreq
[2020-06-27 22:31:10] - Passport Provider ID: saml-emailreq
[2020-06-27 22:31:10] TODO: Creating Trust Relation on chris.gluutwo.org automatically
[2020-06-27 22:31:10] 
[2020-06-27 22:31:10] - User data:
[2020-06-27 22:31:10] USER_NAME: josephdoe
[2020-06-27 22:31:10] USER_PASSWORD: test123
[2020-06-27 22:31:10] USER_MAIL: jo-sef@test.com
[2020-06-27 22:31:10] USER_GIVEN: john
[2020-06-27 22:31:10] USER_SUR: doe
[2020-06-27 22:31:10] 
[2020-06-27 22:31:10] ----------------------------------------------------------------------------
[2020-06-27 22:31:10] RUNNING BLACKBOX BDT TESTS:
[2020-06-27 22:31:10] ----------------------------------------------------------------------------
[2020-06-27 22:31:10] 
[2020-06-27 22:31:11] Feature: accessing protected content # tests/behaver/features/protected-content.feature:1
[2020-06-27 22:31:17] 
[2020-06-27 22:31:17]   Scenario: Not authenticated user access protected content  # tests/behaver/features/protected-content.feature:3
[2020-06-27 22:31:17]     Given that user exists in provider                       # tests/behaver/features/steps/protected-content.py:30
[2020-06-27 22:31:17] 
[2020-06-27 22:31:17]     When user tries to access protected content page         # tests/behaver/features/steps/protected-content.py:131
[2020-06-27 22:31:24] 
[2020-06-27 22:31:24]     Then user should be redirected to login page             # tests/behaver/features/steps/protected-content.py:140
[2020-06-27 22:31:29] 
[2020-06-27 22:31:37] 
[2020-06-27 22:31:37]   Scenario: Authenticated user access protected content  # tests/behaver/features/protected-content.feature:9
[2020-06-27 22:31:37]     Given that user exists in provider                   # tests/behaver/features/steps/protected-content.py:30
[2020-06-27 22:31:37] 
[2020-06-27 22:31:37]     And user is authenticated                            # tests/behaver/features/steps/protected-content.py:35
[2020-06-27 22:32:10] 
[2020-06-27 22:32:10]     When user tries to access protected content page     # tests/behaver/features/steps/protected-content.py:131
[2020-06-27 22:32:15] 
[2020-06-27 22:32:15]     Then user should access protected content            # tests/behaver/features/steps/protected-content.py:155
[2020-06-27 22:32:15] 
[2020-06-27 22:32:17] 
[2020-06-27 22:32:17] 1 feature passed, 0 failed, 0 skipped
[2020-06-27 22:32:17] 2 scenarios passed, 0 failed, 0 skipped
[2020-06-27 22:32:17] 7 steps passed, 0 failed, 0 skipped, 0 undefined
[2020-06-27 22:32:17] Took 0m50.407s
[2020-06-27 22:32:17] 
[2020-06-27 22:32:17] ----------------------------------------------------------------------------
[2020-06-27 22:32:17] 
[2020-06-27 22:32:17] BLACKBOX BDT TESTS FINISHED FOR TEST CASE: PASSPORT-SAML-DEFAULT-EMAILREQ
[2020-06-27 22:32:17] ============================================================================
[2020-06-27 22:32:17] Deleting test users on chris.gluutwo.org...
[2020-06-27 22:32:18] User deleted from idp/oidc provider via API.
[2020-06-27 22:32:18] Creating test user on chris.gluutwo.org...
[2020-06-27 22:32:21] User created with success via API...
[2020-06-27 22:32:21] ============================================================================
[2020-06-27 22:32:21] 
[2020-06-27 22:32:21] STARTING: PASSPORT-SAML-DEFAULT-EMAILLINK
[2020-06-27 22:32:21] 
[2020-06-27 22:32:21] ============================================================================
[2020-06-27 22:32:21] 
[2020-06-27 22:32:21] - Provider type: IDP
[2020-06-27 22:32:21] - Type: passport-saml
[2020-06-27 22:32:21] - Flow: default emaillink
[2020-06-27 22:32:21] - Passport Provider ID: saml-emaillink
[2020-06-27 22:32:21] TODO: Creating Trust Relation on chris.gluutwo.org automatically
[2020-06-27 22:32:21] 
[2020-06-27 22:32:21] - User data:
[2020-06-27 22:32:21] USER_NAME: josephdoe2
[2020-06-27 22:32:21] USER_PASSWORD: test123
[2020-06-27 22:32:21] USER_MAIL: jo-sef@test.com
[2020-06-27 22:32:21] USER_GIVEN: john
[2020-06-27 22:32:21] USER_SUR: doe
[2020-06-27 22:32:21] 
[2020-06-27 22:32:21] ----------------------------------------------------------------------------
[2020-06-27 22:32:21] RUNNING BLACKBOX BDT TESTS:
[2020-06-27 22:32:21] ----------------------------------------------------------------------------
[2020-06-27 22:32:21] 
[2020-06-27 22:32:21] Feature: accessing protected content # tests/behaver/features/protected-content.feature:1
[2020-06-27 22:32:28] 
[2020-06-27 22:32:28]   Scenario: Not authenticated user access protected content  # tests/behaver/features/protected-content.feature:3
[2020-06-27 22:32:28]     Given that user exists in provider                       # tests/behaver/features/steps/protected-content.py:30
[2020-06-27 22:32:28] 
[2020-06-27 22:32:28]     When user tries to access protected content page         # tests/behaver/features/steps/protected-content.py:131
[2020-06-27 22:32:37] 
[2020-06-27 22:32:37]     Then user should be redirected to login page             # tests/behaver/features/steps/protected-content.py:140
[2020-06-27 22:32:41] 
[2020-06-27 22:32:51] 
[2020-06-27 22:32:51]   Scenario: Authenticated user access protected content  # tests/behaver/features/protected-content.feature:9
[2020-06-27 22:32:51]     Given that user exists in provider                   # tests/behaver/features/steps/protected-content.py:30
[2020-06-27 22:32:51] 
[2020-06-27 22:32:51]     And user is authenticated                            # tests/behaver/features/steps/protected-content.py:35
[2020-06-27 22:33:22] 
[2020-06-27 22:33:22]     When user tries to access protected content page     # tests/behaver/features/steps/protected-content.py:131
[2020-06-27 22:33:28] 
[2020-06-27 22:33:28]     Then user should access protected content            # tests/behaver/features/steps/protected-content.py:155
[2020-06-27 22:33:28] 
[2020-06-27 22:33:30] 
[2020-06-27 22:33:30] 1 feature passed, 0 failed, 0 skipped
[2020-06-27 22:33:30] 2 scenarios passed, 0 failed, 0 skipped
[2020-06-27 22:33:30] 7 steps passed, 0 failed, 0 skipped, 0 undefined
[2020-06-27 22:33:30] Took 0m51.238s
[2020-06-27 22:33:31] Feature: e-mail linking # tests/behaver/features/email-linking.feature:1
[2020-06-27 22:33:31]   Me as a gluu customer
[2020-06-27 22:33:31]   Want to have users authentication methods linked by email
[2020-06-27 22:33:38]   To keep my information organized
[2020-06-27 22:33:38]   Scenario: Linking e-mail after first authentication on second provider  # tests/behaver/features/email-linking.feature:7
[2020-06-27 22:33:38]     Given user already authenticated with another provider                # tests/behaver/features/steps/email-linking.py:1
[2020-06-27 22:33:38] 
[2020-06-27 22:33:38]       Traceback (most recent call last):
[2020-06-27 22:33:38]         File "/root/dev/gluu-inbound-testing/venv/lib/python3.6/site-packages/behave/model.py", line 1329, in run
[2020-06-27 22:33:38]           match.run(runner.context)
[2020-06-27 22:33:38]         File "/root/dev/gluu-inbound-testing/venv/lib/python3.6/site-packages/behave/matchers.py", line 98, in run
[2020-06-27 22:33:38]           self.func(context, *args, **kwargs)
[2020-06-27 22:33:38]         File "tests/behaver/features/steps/email-linking.py", line 3, in check_if_there_is_any_authentication_method_for_user
[2020-06-27 22:33:38]           raise NotImplementedError(u'STEP: Given user already authenticated with another provider')
[2020-06-27 22:33:38]       NotImplementedError: STEP: Given user already authenticated with another provider
[2020-06-27 22:33:38] 
[2020-06-27 22:33:40]     And user has email attribute                                          # None
[2020-06-27 22:33:40]     When user authenticates                                               # None
[2020-06-27 22:33:40]     Then user profile should have both authentication methods             # None
[2020-06-27 22:33:40] 
[2020-06-27 22:33:40] 
[2020-06-27 22:33:40] Failing scenarios:
[2020-06-27 22:33:40]   tests/behaver/features/email-linking.feature:7  Linking e-mail after first authentication on second provider
[2020-06-27 22:33:40] 
[2020-06-27 22:33:40] 0 features passed, 1 failed, 0 skipped
[2020-06-27 22:33:40] 0 scenarios passed, 1 failed, 0 skipped
[2020-06-27 22:33:40] 0 steps passed, 1 failed, 3 skipped, 0 undefined
[2020-06-27 22:33:40] Took 0m0.004s
[2020-06-27 22:33:40] 
[2020-06-27 22:33:40] ----------------------------------------------------------------------------
[2020-06-27 22:33:40] 
[2020-06-27 22:33:40] BLACKBOX BDT TESTS FINISHED FOR TEST CASE: PASSPORT-SAML-DEFAULT-EMAILLINK
[2020-06-27 22:33:40] ============================================================================
[2020-06-27 22:33:40] Deleting test users on chris.gluutwo.org...
[2020-06-27 22:33:41] User deleted from idp/oidc provider via API.
[2020-06-27 22:33:41] ALL TEST FINISHED.
[2020-06-27 22:33:41] =====================================================================

```