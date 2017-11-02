# SAML IDP MultiAuthn interception script

## Instructions 

>We are going to follow [sequence diagram](https://github.com/GluuFederation/gluu-passport/wiki/Passport-Inbound-SSO#sequence-diagram) to use this project

### Steps
1) We need OpenID connect client to send Authentication request to interception script.
    1) We assueme that you know how to create openid connect client in gluu server. For more details you can follow this [link](https://gluu.org/docs/ce/admin-guide/openid-connect/#client-registration-configuration).
    1) If you have not create new separate strategy,In your created client set `passport` as `arc_value`  or if you have created separate script than set `acr_value` as according to it. If you have followed [link](https://github.com/GluuFederation/gluu-passport/wiki/Steps-for-creating--SAML_IDP_MultiAuthn_interception_script) and created strategy with name `passportsaml` your acr_value will be passportsaml.
    1) set redirect_uri as per your project requirements.
1)Now we will use this client for Authentication requests.
    1) We need to call standard gluu GET Authentication request using created clientID and acr_value.
    1) Follow [GLuu openid-connect-api](https://gluu.org/docs/ce/api-guide/openid-connect-api/#requestauthorizationget)to create authentication request
    1) Additionally we need to add state and nonce as query params with created  authentication request.
    1) state -> base64 of json {"provider":"<idp_name>"}.    
    1) Nonce -> String value used to associate a Client session with an ID Token, and to mitigate replay attacks. The value is passed through unmodified from the Authorization Request to the ID Token. Sufficient entropy MUST be present in the nonce values used to prevent attackers from guessing values.
    ```java
      //Example for generating getAuthentication request 
    
   
        import com.google.common.collect.Lists;
        import org.xdi.oxauth.client.AuthorizationRequest;
        import org.xdi.oxauth.model.common.ResponseType;
        
        import java.util.Random;
        
        public class OpenIdGenerator {
        
            static String clientid = "your_client_id";
            static String redirect_uri = "redirect_uril";
            static String host = "you glue host";
            static String acr_value = "acr_value";
        
        
            public static void main(String[] args) throws Exception {
                String nonce = String.valueOf(randInt(100000000, 999999999));
                AuthorizationRequest authorizationRequest = new AuthorizationRequest(Lists.newArrayList(ResponseType.CODE, ResponseType.ID_TOKEN)
                        , clientid
                        , Lists.newArrayList("openid", "profile")
                        , redirect_uri, String.valueOf(randInt(100000000, 999999999)));
                authorizationRequest.setRedirectUri(redirect_uri);
                authorizationRequest.setState("eyJwcm92aWRlciI6ImlkcDEifQ=="); //base64 of json {"provider":"idp1"}
                authorizationRequest.setAcrValues(Lists.newArrayList(acr_value));
                String queryString = "https://" + host + "/oxauth/authorize?" + authorizationRequest.getQueryString();
                System.out.println(queryString);
            }
        
            public static int randInt(int min, int max) {
        
                // Usually this can be a field rather than a method variable
                Random rand = new Random();
        
                // nextInt is normally exclusive of the top value,
                // so add 1 to make it inclusive
                int randomNum = rand.nextInt((max - min) + 1) + min;
        
                return randomNum;
            }
        }
     
     //output will be like this :- https://gluu.evp.org/oxauth/authorize?response_type=code+id_token&client_id=%40%215C0B.B148.7E63.326C%210001%21562E.F01E%210008%21664D.7760.0EC3.762D&scope=openid+profile&redirect_uri=https%3A%2F%2Flocalhost%3A8080&state=eyJwcm92aWRlciI6ImlkcDEifQ%3D%3D&nonce=232334315&acr_values=passportsaml
    ```
1) open generated links will lead your application for `SAML IDP MultiAuthentiocation` flow. 