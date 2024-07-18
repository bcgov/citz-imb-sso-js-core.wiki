# JWT Payloads

Tokens are retrieved from the [Keycloak OIDC Playground] and are decoded using [JWT].

<br />

## Refresh Token

The decoded refresh token is identical between identity providers.

<details>
<summary>Expand to display decoded refresh token types.</summary>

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
<summary>Expand to display decoded IDIR JWT types.</summary>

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
  scope: string;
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
<summary>Expand to display decoded Azure IDIR JWT types.</summary>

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
  scope: string;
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
<summary>Expand to display decoded BCeID JWT types.</summary>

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
  scope: string;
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
<summary>Expand to display decoded GitHub JWT types.</summary>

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
  scope: string;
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
