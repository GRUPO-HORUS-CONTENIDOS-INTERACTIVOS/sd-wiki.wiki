## Download & Run

[https://www.baeldung.com/spring-boot-keycloak](https://www.baeldung.com/spring-boot-keycloak)

## Integrate w/ Spring Boot

(generic spring boot tutorial) [https://spring.io/guides/gs/securing-web/](https://spring.io/guides/gs/securing-web/)

Remember to add the redirect url for the Springboot app

## React

[https://github.com/keycloak/keycloak/pull/7393#issuecomment-773502862](https://github.com/keycloak/keycloak/pull/7393#issuecomment-773502862)

[https://github.com/react-keycloak/react-keycloak](https://github.com/react-keycloak/react-keycloak)

[https://github.com/keycloak/keycloak-documentation/blob/master/securing_apps/topics/oidc/javascript-adapter.adoc](https://github.com/keycloak/keycloak-documentation/blob/master/securing_apps/topics/oidc/javascript-adapter.adoc)

- Remember to add the redirect url for the react app
- Set weborigins to "+"

## ORGANIZE

[https://lucid.app/lucidchart/c4e030a8-08d2-4b9f-a1f3-b0e08552bdd6/edit?beaconFlowId=3799B12CA9D46823&invitationId=inv_115837ba-29e0-46c4-8e70-8307d2efafb6&page=0_0#](https://www.notion.so/c4e030a808d24b9fa1f3b0e08552bdd6)

[https://www.keycloak.org/docs-api/15.0/rest-api/index.html](https://www.keycloak.org/docs-api/15.0/rest-api/index.html)[https://www.baeldung.com/spring-boot-keycloak](https://www.baeldung.com/spring-boot-keycloak)[https://github.com/react-keycloak/react-keycloak](https://github.com/react-keycloak/react-keycloak)[https://github.com/keycloak/keycloak/tree/master/adapters/oidc/js](https://github.com/keycloak/keycloak/tree/master/adapters/oidc/js)[https://github.com/keycloak/keycloak-documentation/blob/master/securing_apps/topics/oidc/javascript-adapter.adoc](https://github.com/keycloak/keycloak-documentation/blob/master/securing_apps/topics/oidc/javascript-adapter.adoc)[https://scalac.io/blog/user-authentication-keycloak-1/](https://scalac.io/blog/user-authentication-keycloak-1/)[https://www.keycloak.org/docs/latest/securing_apps/index.html#javascript-adapter-reference](https://www.keycloak.org/docs/latest/securing_apps/index.html#javascript-adapter-reference)[https://www.baeldung.com/postman-keycloak-endpoints](https://www.baeldung.com/postman-keycloak-endpoints)

## Keycloak JWT


```json
{
  "exp": 1634926652,
  "iat": 1634926352,
  "jti": "1c05e119-2a34-4c93-aaba-9dcc1474f801",
  "iss": "http://localhost:8180/auth/realms/SD-users",
  "aud": "account",
  "sub": "7aae1721-3079-4ddf-b445-cb74e776f6ae",
  "typ": "Bearer",
  "azp": "sd-backend",
  "session_state": "e282b074-13ca-462a-82c1-4bf5f828fe25",
  "acr": "1",
  "realm_access": {
    "roles": [
      "default-roles-sd-users",
      "offline_access",
      "uma_authorization",
      "user"
    ]
  },
  "resource_access": {
    "account": {
      "roles": [
        "manage-account",
        "manage-account-links",
        "view-profile"
      ]
    }
  },
  "scope": "email profile",
  "sid": "e282b074-13ca-462a-82c1-4bf5f828fe25",
  "email_verified": false,
  "preferred_username": "user"
}

```


## Cognito JWT

```json
{
  "sub": "f1b9b9e6-736e-48da-8440-876962b887f1",
  "event_id": "f7b0ce1a-a40c-40ce-91d9-66dded35bdd1",
  "token_use": "access",
  "scope": "aws.cognito.signin.user.admin",
  "auth_time": 1634926560,
  "iss": "https://cognito-idp.us-east-1.amazonaws.com/us-east-1_lSCqtTogp",
  "exp": 1634926860,
  "iat": 1634926560,
  "jti": "d154b9f2-a217-4a96-bb98-b59371559dff",
  "client_id": "pr0tp48agiuasd1dopfoh9vqa",
  "username": "mf110003"
}

```