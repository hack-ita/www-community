---
layout: col-sidebar
title: "JSON Web Token (JWT) Security Testing"
author: "HackITA"
contributors: []
permalink: /JSON_Web_Token_Security_Testing
tags: ["JWT", "Authentication", "API Security", "Testing"]
---

{% include writers.html %}

# JSON Web Token (JWT) Security Testing

JSON Web Tokens (JWTs) are commonly used to carry authentication and authorization information between clients and services. A signed JWT provides integrity, not confidentiality: its claims can normally be read by anyone holding the token. Security therefore depends on how the application validates the signature, selects keys, checks claims, and enforces authorization.

This page provides a vendor-neutral checklist for assessing JWT implementations during an authorized security test. It is not a recommendation to replace JWTs; it describes controls that should be verified when an application uses them.

## 1. Identify the token profile

Before testing, determine which token type is in use and what the application expects:

- A signed JWS commonly has three dot-separated parts: protected header, payload, and signature.
- An encrypted JWE commonly has five parts.
- An access token, ID token, and refresh token have different purposes and should not be interchangeable.
- Record the expected issuer, audience, signing algorithm, key source, lifetime, and intended recipient.

Do not assume that a token is safe because it decodes successfully. Decoding is not signature verification.

## 2. Verify signature validation and algorithm restrictions

Confirm that every protected endpoint rejects tokens with an invalid, missing, or altered signature. The application should configure an explicit allowlist of signing algorithms rather than trusting the `alg` value supplied by an untrusted token.

Check that:

- unsigned tokens are rejected;
- a token signed with an unexpected algorithm is rejected;
- each key is bound to the algorithm for which it was provisioned;
- symmetric and asymmetric key handling cannot be confused;
- cryptographic libraries are maintained and configured according to current guidance.

A successful response alone is not proof of a vulnerability. Verify whether the response exposes data or actions that the test identity should not access.

## 3. Review key selection and remote key handling

The `kid` header parameter is a key identifier, not a trusted file path or database query. The server should resolve it through a controlled key set and reject unknown identifiers safely.

If the implementation supports `jwk`, `jku`, `x5u`, or `x5c`, verify that it does not blindly trust keys or certificate locations supplied by the token. Remote key retrieval should be tied to a preconfigured issuer and trusted locations, with appropriate network restrictions and certificate validation.

Review key rotation as well: old keys should remain available only for the documented overlap period, and compromised keys should be revocable.

## 4. Validate claims and token context

The application should validate the claims required by its token profile:

- `iss`: the issuer must match the expected identity provider.
- `aud`: the token must be intended for the receiving service.
- `exp` and `nbf`: expiry and not-before constraints must be enforced, with only a small, documented clock-skew allowance.
- `iat`: issuance time should be checked where required by the application.
- `sub`: the subject must map to the expected identity.
- `jti`: where used for replay prevention or revocation, its lifecycle must be enforced.

Also verify token type and purpose. An ID token should not automatically be accepted as an API access token, and a token issued for one service should not be accepted by another.

## 5. Separate authentication from authorization

A valid signature proves that a trusted issuer signed the token; it does not prove that the current user may access every requested resource.

Test authorization independently:

- Can a user access another user's object by changing an identifier?
- Are tenant, organization, and account boundaries enforced server-side?
- Are roles and scopes checked for every sensitive operation?
- Does the server rely on client-controlled data instead of its own authorization policy?
- Are privilege changes reflected promptly, or can an old token retain permissions longer than intended?

The expected result is that a correctly authenticated user receives only the data and actions allowed by the server-side policy.

## 6. Review storage, lifetime, and revocation

Assess where tokens are stored and how they are transmitted. Avoid placing bearer tokens in URLs, where they can leak through browser history, logs, analytics, and referrer headers. Protect browser storage against the relevant cross-site scripting and cross-site request forgery risks.

Access tokens should have a limited lifetime appropriate to their use. Refresh tokens should be protected, rotated when used where supported, and monitored for reuse. Verify what happens after logout, password changes, account disablement, and key rotation; document any intentional revocation delay.

## 7. Reporting checklist

For each test, record the endpoint, token type, identity and role used, expected policy, controlled change, observed response, and security impact. Redact live tokens and secrets from evidence. Report only demonstrated authorization or validation failures, not merely unusual token fields or parser errors.

A sound implementation uses an explicit algorithm allowlist, trusted key configuration, strict claim validation, server-side authorization, short-lived credentials, and a documented revocation strategy.

## Further reading

- [RFC 7519: JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519)
- [RFC 8725: JSON Web Token Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725)
- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
- [JWT security testing guide (Italian)](https://hackita.it/articoli/jwt/) — a practical walkthrough of JWT testing scenarios and mitigations.
