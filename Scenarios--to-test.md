
|acr|provider type|default flow|default + request for email|default + email linking|preselecting provider|idp-initiated|
|-|-|-|-|-|-|-|
|passport-saml|IDP|SUCCESS|SUCCESS||||
|passport-social|oauth provider|||||NA|
|passport-social|oidc provider - straight|||||NA|
|passport-social|oidc provider - with oxd|||||NA|

```
[2020-06-26 17:54:50] PLEASE DO NOT INTERRUPT
[2020-06-26 17:54:50] ============================================================================
[2020-06-26 17:54:50] Setting up environment....
[2020-06-26 17:54:50] PASSPORT_HOST=chris.gluuthree.org
[2020-06-26 17:54:50] PROVIDER_HOST=chris.gluutwo.org
[2020-06-26 17:54:50] CLIENT_HOST=chris.testingenv.org
[2020-06-26 17:54:50] API_CLIENT_ID=59376804-e84b-411a-9492-653d14e52c24
[2020-06-26 17:54:50] API_CLIENT_SECRET=Test123$
[2020-06-26 17:54:50] ============================================================================
[2020-06-26 17:54:50] Creating test user on chris.gluutwo.org...
[2020-06-26 17:54:53] User created with success via API...
[2020-06-26 17:54:53] ============================================================================
[2020-06-26 17:54:53] 
[2020-06-26 17:54:53] STARTING: PASSPORT-SAML-DEFAULT
[2020-06-26 17:54:53] 
[2020-06-26 17:54:53] ============================================================================
[2020-06-26 17:54:53] 
[2020-06-26 17:54:53] - Provider type: IDP
[2020-06-26 17:54:53] - Type: passport-saml
[2020-06-26 17:54:53] - Flow: default
[2020-06-26 17:54:53] - Passport Provider ID: saml-only-1
[2020-06-26 17:54:53] TODO: Creating Trust Relation on chris.gluutwo.org automatically
[2020-06-26 17:54:53] 
[2020-06-26 17:54:53] - User data:
[2020-06-26 17:54:53] USER_NAME: johndoe22
[2020-06-26 17:54:53] USER_PASSWORD: test123
[2020-06-26 17:54:53] USER_MAIL: johndoe22@test.ocom
[2020-06-26 17:54:53] USER_GIVEN: john
[2020-06-26 17:54:53] USER_SUR: doe
[2020-06-26 17:54:53] 
[2020-06-26 17:54:53] ----------------------------------------------------------------------------
[2020-06-26 17:54:53] RUNNING BLACKBOX BDD TESTS:
[2020-06-26 17:54:53] ----------------------------------------------------------------------------
[2020-06-26 17:54:53] 
[2020-06-26 17:54:54] Feature: accessing protected content # tests/behaver/features/inbound-saml.feature:1
[2020-06-26 17:54:58] 
[2020-06-26 17:54:58]   Scenario: Not authenticated user access protected content  # tests/behaver/features/inbound-saml.feature:3
[2020-06-26 17:54:58]     Given that user exists in provider                       # tests/behaver/features/steps/protected-content.py:29
[2020-06-26 17:54:58] 
[2020-06-26 17:54:58]     When user tries to access protected content page         # tests/behaver/features/steps/protected-content.py:128
[2020-06-26 17:55:03] 
[2020-06-26 17:55:03]     Then user should be redirected to login page             # tests/behaver/features/steps/protected-content.py:137
[2020-06-26 17:55:07] 
[2020-06-26 17:55:13] 
[2020-06-26 17:55:13]   Scenario: Authenticated user access protected content  # tests/behaver/features/inbound-saml.feature:9
[2020-06-26 17:55:13]     Given that user exists in provider                   # tests/behaver/features/steps/protected-content.py:29
[2020-06-26 17:55:13] 
[2020-06-26 17:55:13]     And user is authenticated                            # tests/behaver/features/steps/protected-content.py:34
[2020-06-26 17:55:32] 
[2020-06-26 17:55:32]     When user tries to access protected content page     # tests/behaver/features/steps/protected-content.py:128
[2020-06-26 17:55:36] 
[2020-06-26 17:55:36]     Then user should access protected content            # tests/behaver/features/steps/protected-content.py:152
[2020-06-26 17:55:36] 
[2020-06-26 17:55:38] 
[2020-06-26 17:55:38] 1 feature passed, 0 failed, 0 skipped
[2020-06-26 17:55:38] 2 scenarios passed, 0 failed, 0 skipped
[2020-06-26 17:55:38] 7 steps passed, 0 failed, 0 skipped, 0 undefined
[2020-06-26 17:55:38] Took 0m32.163s
[2020-06-26 17:55:38] 
[2020-06-26 17:55:38] ----------------------------------------------------------------------------
[2020-06-26 17:55:38] 
[2020-06-26 17:55:38] BLACKBOX BDD TESTS FINISHED FOR TEST CASE: PASSPORT-SAML-DEFAULT
[2020-06-26 17:55:38] ============================================================================
[2020-06-26 17:55:38] Deleting test user on chris.gluutwo.org...
[2020-06-26 17:55:39] User deleted from idp/oidc provider via API.
[2020-06-26 17:55:39] Creating test user on chris.gluutwo.org...
[2020-06-26 17:55:42] User created with success via API...
[2020-06-26 17:55:42] ============================================================================
[2020-06-26 17:55:42] 
[2020-06-26 17:55:42] STARTING: PASSPORT-SAML-DEFAULT-EMAILREQ
[2020-06-26 17:55:42] 
[2020-06-26 17:55:42] ============================================================================
[2020-06-26 17:55:42] 
[2020-06-26 17:55:42] - Provider type: IDP
[2020-06-26 17:55:42] - Type: passport-saml
[2020-06-26 17:55:42] - Flow: default emailreq
[2020-06-26 17:55:42] - Passport Provider ID: saml-emailreq
[2020-06-26 17:55:42] TODO: Creating Trust Relation on chris.gluutwo.org automatically
[2020-06-26 17:55:42] 
[2020-06-26 17:55:42] - User data:
[2020-06-26 17:55:42] USER_NAME: josephdoe
[2020-06-26 17:55:42] USER_PASSWORD: test123
[2020-06-26 17:55:42] USER_MAIL: jo-sef@test.com
[2020-06-26 17:55:42] USER_GIVEN: john
[2020-06-26 17:55:42] USER_SUR: doe
[2020-06-26 17:55:42] 
[2020-06-26 17:55:42] ----------------------------------------------------------------------------
[2020-06-26 17:55:42] RUNNING BLACKBOX BDD TESTS:
[2020-06-26 17:55:42] ----------------------------------------------------------------------------
[2020-06-26 17:55:42] 
[2020-06-26 17:55:42] Feature: accessing protected content # tests/behaver/features/inbound-saml.feature:1
[2020-06-26 17:55:47] 
[2020-06-26 17:55:47]   Scenario: Not authenticated user access protected content  # tests/behaver/features/inbound-saml.feature:3
[2020-06-26 17:55:47]     Given that user exists in provider                       # tests/behaver/features/steps/protected-content.py:29
[2020-06-26 17:55:47] 
[2020-06-26 17:55:47]     When user tries to access protected content page         # tests/behaver/features/steps/protected-content.py:128
[2020-06-26 17:55:52] 
[2020-06-26 17:55:52]     Then user should be redirected to login page             # tests/behaver/features/steps/protected-content.py:137
[2020-06-26 17:55:56] 
[2020-06-26 17:56:02] 
[2020-06-26 17:56:02]   Scenario: Authenticated user access protected content  # tests/behaver/features/inbound-saml.feature:9
[2020-06-26 17:56:02]     Given that user exists in provider                   # tests/behaver/features/steps/protected-content.py:29
[2020-06-26 17:56:02] 
[2020-06-26 17:56:02]     And user is authenticated                            # tests/behaver/features/steps/protected-content.py:34
[2020-06-26 17:56:28] 
[2020-06-26 17:56:28]     When user tries to access protected content page     # tests/behaver/features/steps/protected-content.py:128
[2020-06-26 17:56:33] 
[2020-06-26 17:56:33]     Then user should access protected content            # tests/behaver/features/steps/protected-content.py:152
[2020-06-26 17:56:33] 
[2020-06-26 17:56:36] 
[2020-06-26 17:56:36] 1 feature passed, 0 failed, 0 skipped
[2020-06-26 17:56:36] 2 scenarios passed, 0 failed, 0 skipped
[2020-06-26 17:56:36] 7 steps passed, 0 failed, 0 skipped, 0 undefined
[2020-06-26 17:56:36] Took 0m39.334s
[2020-06-26 17:56:36] 
[2020-06-26 17:56:36] ----------------------------------------------------------------------------
[2020-06-26 17:56:36] 
[2020-06-26 17:56:36] BLACKBOX BDD TESTS FINISHED FOR TEST CASE: PASSPORT-SAML-DEFAULT-EMAILREQ
[2020-06-26 17:56:36] ============================================================================
[2020-06-26 17:56:36] Deleting test user on chris.gluutwo.org...
[2020-06-26 17:56:37] User deleted from idp/oidc provider via API.
[2020-06-26 17:56:37] Job finished.
[2020-06-26 17:56:37] =====================================================================

```