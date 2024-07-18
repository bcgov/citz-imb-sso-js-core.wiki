<details>
<summary><code>Expand to see "What is a JWT?"</code></summary>

<br />

A JSON Web Token (JWT) is a compact, URL-safe means of representing claims to be transferred between two parties. The claims in a JWT are encoded as a JSON object that is used as the payload of a JSON Web Signature (JWS) structure or as the plaintext of a JSON Web Encryption (JWE) structure, enabling the claims to be digitally signed or integrity-protected with a Message Authentication Code (MAC) and/or encrypted.

A JWT consists of three parts, separated by dots, the `header`, `payload`, and `signature`.

The payload is the part of the JWT where the claims are stored. The claims are encoded as a JSON object and typically contain information about the user and metadata about the token itself.

#### `Registered Claims`: 
A set of predefined claims which are not mandatory but recommended, to provide a set of useful, interoperable claims. 

<details>
<summary><code>Expand to see examples.</code></summary>

<br />

- `iss` (issuer): Identifies the principal that issued the JWT.
- `sub` (subject): Identifies the principal that is the subject of the JWT.
- `aud` (audience): Identifies the recipients that the JWT is intended for.
- `exp` (expiration time): Identifies the expiration time on or after which the JWT must not be accepted for processing.
- `iat` (issued at): Identifies the time at which the JWT was issued.
- `jti` (JWT ID): Provides a unique identifier for the JWT.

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

<!-- Reference Links -->

[Keycloak OIDC Playground]: https://bcgov.github.io/keycloak-example-apps
[JWT]: https://jwt.io
