<details>
<summary><code>Expand to see "What is a JWT?"</code></summary>

<br />

A JSON Web Token (JWT) is a compact, URL-safe means of representing claims to be transferred between two parties. The claims in a JWT are encoded as a JSON object that is used as the payload of a JSON Web Signature (JWS) structure or as the plaintext of a JSON Web Encryption (JWE) structure, enabling the claims to be digitally signed or integrity-protected with a Message Authentication Code (MAC) and/or encrypted.

A JWT consists of three parts, separated by dots, the `header`, `payload`, and `signature`.

The payload is the part of the JWT where the claims are stored. The claims are encoded as a JSON object and typically contain information about the user and metadata about the token itself.

#### `Registered Claims`
A set of predefined claims which are not mandatory but recommended, to provide a set of useful, interoperable claims.

<details>
<summary><code>Expand to see examples.</code></summary>

<br />

1. **iss (issuer)**:
   - **Description**: Identifies the principal that issued the JWT.
   - **Example**: `"iss": "https://dev.loginproxy.gov.bc.ca/auth/realms/standard"`

2. **sub (subject)**:
   - **Description**: Identifies the principal that is the subject of the JWT.
   - **Example**: `"sub": "a7802c34d2x7a9e7ed15923550158@idir"`

3. **aud (audience)**:
   - **Description**: Identifies the recipients that the JWT is intended for.
   - **Example**: `"aud": "test-client"`

4. **exp (expiration time)**:
   - **Description**: Identifies the expiration time on or after which the JWT must not be accepted for processing.
   - **Example**: `"exp": 1721324725` (timestamp in seconds since the Unix epoch)

5. **iat (issued at)**:
   - **Description**: Identifies the time at which the JWT was issued.
   - **Example**: `"iat": 1721324425` (timestamp in seconds since the Unix epoch)

6. **jti (JWT ID)**:
   - **Description**: Provides a unique identifier for the JWT.
   - **Example**: `"jti": "863cab76-b5ae-4f75-b465-b6f2cbedca3a"`

7. **auth_time (authentication time)**:
   - **Description**: Identifies the time at which the authentication occurred.
   - **Example**: `"auth_time": 1721324424` (timestamp in seconds since the Unix epoch)

8. **nonce**:
   - **Description**: A string value used to associate a client session with an ID token and to mitigate replay attacks.
   - **Example**: `"nonce": "27762359-1ff0-4763-be13-bf7642bd77da"`

9. **azp (authorized party)**:
    - **Description**: Identifies the party to which the ID token was issued.
    - **Example**: `"azp": "test-client"`

10. **at_hash**:
    - **Description**: Provides a hash of the access token. Used to validate the access token.
    - **Example**: `"at_hash": "IXj1EcPkfxdNPk-dW9J_uA"`

11. **scope**:
    - **Description**: Describes the scope of the access token.
    - **Example**: `"scope": "openid"`

</details>

#### `Private Claims`
Custom claims created to share information between parties that agree on using them. They are specific to the application or system.

<details>
<summary><code>Expand to see examples.</code></summary>

<br />

1. **idir_user_guid**:
   - **Description**: A unique identifier for the user in IDIR.
   - **Example**: `"idir_user_guid": "A7802C3X72784EFA9E7ED36023770152"`

2. **idir_username**:
   - **Description**: The username of the user in IDIR.
   - **Example**: `"idir_username": "JOHNDOE"`

3. **bceid_user_guid**:
   - **Description**: A unique identifier for the user in BCeID.
   - **Example**: `"bceid_user_guid": "041351H8614B41658C0E2452772028CZ"`

4. **bceid_username**:
   - **Description**: The username of the user in BCeID.
   - **Example**: `"bceid_username": "johndoe"`

5. **github_username**:
   - **Description**: The username of the user on GitHub.
   - **Example**: `"github_username": "JohnDoe"`

6. **github_id**:
   - **Description**: A unique identifier for the user on GitHub.
   - **Example**: `"github_id": "46311576"`

7. **orgs**:
   - **Description**: Organizations the user is part of on GitHub.
   - **Example**: `"orgs": "bcgov BCDevOps"`

</details>

</details>

<br />

The token payloads listed below were retrieved from the [Keycloak OIDC Playground] and decoded using [JWT].

> [!NOTE]
> Use `preferred_username` property as a unique identifier for the user.  
> It is a combination of the user's guid or id and the identity provider.  
> It is formatted like so `<guid>@<identity_provider>`.

<br />

## Refresh Token

The decoded refresh token is identical between identity providers.

<details>
<summary><code>Expand to display decoded refresh token types.</code></summary>

### Decoded Refresh Token JWT Payload

```TypeScript
type DecodedRefreshTokenPayload = {
  exp: number;
  iat: number;
  jti: string;
  iss: string;
  aud: string;
  sub: string;
  typ: string;
  azp: string;
  nonce: string;
  session_state: string;
  scope: string;
  sid: string;
};
```

</details>

<br />

## IDIR

**Identity Provider Hint**: `idir`

<details>
<summary><code>Expand to display decoded IDIR JWT types.</code></summary>

### Decoded Access or ID Token JWT Payload

```TypeScript
type DecodedAccessIDTokenPayload = {
  exp: number;
  iat: number;
  auth_time: number;
  jti: string;
  iss: string;
  aud: string;
  sub: string;
  typ: string;
  azp: string;
  nonce: string;
  session_state: string;
  scope: string; // Included in access token but not id token.
  at_hash: string; // Included in id token but not access token.
  sid: string;
  idir_user_guid: string;
  identity_provider: string;
  idir_username: string;
  email_verified: boolean;
  name: string;
  preferred_username: string;
  display_name: string;
  given_name: string;
  family_name: string;
  email: string;
};
```

</details>

<br />

## Azure IDIR

**Identity Provider Hint**: `azureidir`

<details>
<summary><code>Expand to display decoded Azure IDIR JWT types.</code></summary>

### Decoded Access or ID Token JWT Payload

The only difference between this and IDIR is the addition of the `user_principal_name` property.

```TypeScript
type DecodedAccessIDTokenPayload = {
  exp: number;
  iat: number;
  auth_time: number;
  jti: string;
  iss: string;
  aud: string;
  sub: string;
  typ: string;
  azp: string;
  nonce: string;
  session_state: string;
  scope: string; // Included in access token but not id token.
  at_hash: string; // Included in id token but not access token.
  sid: string;
  idir_user_guid: string;
  user_principal_name: string;
  identity_provider: string;
  idir_username: string;
  email_verified: boolean;
  name: string;
  preferred_username: string;
  display_name: string;
  given_name: string;
  family_name: string;
  email: string;
};
```

</details>

<br />

## BCeID

**Identity Provider Hints**: `bceidbasic`, `bceidbusiness`, or `bceidboth`

<details>
<summary><code>Expand to display decoded BCeID JWT types.</code></summary>

### Decoded Access or ID Token JWT Payload

The only differences between this and IDIR is the substitution of the `idir_user_guid` property for `bceid_user_guid`, as well as the `idir_username` property for `bceid_username`.

There is also the addition of `bceid_business_name?: string;` property only for `bceidbusiness`.

```TypeScript
type DecodedAccessIDTokenPayload = {
  exp: number;
  iat: number;
  auth_time: number;
  jti: string;
  iss: string;
  aud: string;
  sub: string;
  typ: string;
  azp: string;
  nonce: string;
  session_state: string;
  scope: string; // Included in access token but not id token.
  at_hash: string; // Included in id token but not access token.
  sid: string;
  bceid_user_guid: string;
  identity_provider: string;
  bceid_username: string;
  email_verified: boolean;
  name: string;
  preferred_username: string;
  display_name: string;
  given_name: string;
  family_name: string;
  email: string;
};
```

</details>

<br />

## GitHub

**Identity Provider Hint**: `githubbcgov`

<details>
<summary><code>Expand to display decoded GitHub JWT types.</code></summary>

### Decoded Access or ID Token JWT Payload

The only differences between this and IDIR is the substitution of the `idir_user_guid` property for `github_id`, as well as the `idir_username` property for `github_username`.

There is also the addition of `orgs` and `org_verified` properties. Additionaly, it's worth noting that `family_name` is an empty string, and `given_name` is the user's full name.

```TypeScript
type DecodedAccessIDTokenPayload = {
  exp: number;
  iat: number;
  auth_time: number;
  jti: string;
  iss: string;
  aud: string;
  sub: string;
  typ: string;
  azp: string;
  nonce: string;
  session_state: string;
  scope: string; // Included in access token but not id token.
  at_hash: string; // Included in id token but not access token.
  sid: string;
  identity_provider: string;
  org_verified: string;
  email_verified: boolean;
  name: string;
  github_username: string;
  github_id: string;
  preferred_username: string;
  orgs: string;
  display_name: string;
  given_name: string;
  family_name: string;
  email: string;
};
```

</details>

<br />

## Digital Credentials

**Identity Provider Hint**: `digitalcredential`

<details>
<summary><code>Expand to display decoded Digital Credential JWT types.</code></summary>

### Decoded Access or ID Token JWT Payload

The differences between this and IDIR is the removal of the following properties: `idir_user_guid`, `idir_username`, `name`, `display_name`, `given_name`, `family_name`, and `email`. The guid is not directly available, but is part of the `preferred_username`. The other personal identifiable attributes such as name are part of the `vc_presented_attributes` property based on what fields are asked for in the `pres_req_conf` and which are granted by the user.

There is also the addition of `pres_req_conf_id` and `vc_presented_attributes` properties.

As part of the `pres_req_conf_id`: `verified-person-bcpc-dev`, `vc_presented_attributes` were `family_name` and `given_names`. Given names are first and middle names separated by space. Values were in uppercase.

```TypeScript
type DecodedAccessIDTokenPayload = {
  exp: number;
  iat: number;
  auth_time: number;
  jti: string;
  iss: string;
  aud: string;
  sub: string;
  typ: string;
  azp: string;
  nonce: string;
  session_state: string;
  scope: string; // Included in access token but not id token.
  at_hash: string; // Included in id token but not access token.
  sid: string;
  identity_provider: string;
  pres_req_conf_id: string;
  email_verified: boolean;
  vc_presented_attributes: string; // JSON stringified object
  preferred_username: string;
};
```

</details>

<!-- Reference Links -->

[Keycloak OIDC Playground]: https://bcgov.github.io/keycloak-example-apps
[JWT]: https://jwt.io
