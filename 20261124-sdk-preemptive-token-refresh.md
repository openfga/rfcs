# Meta
[meta]: #meta
- Name: Preemptive background token refresh in the OpenFGA SDKs
- Start Date: 2026-11-24
- Author(s): [@cluelessno1](https://github.com/cluelessno1)
- Status: Draft <!-- Acceptable values: Draft, Approved, On Hold, Superseded -->
- RFC Pull Request: https://github.com/openfga/rfcs/pull/42
- Relevant Issues: [openfga/java-sdk#388](https://github.com/openfga/java-sdk/issues/388), [openfga/java-sdk#389](https://github.com/openfga/java-sdk/pull/389), [openfga/openfga#3435](https://github.com/openfga/openfga/issues/3435), [openfga/sdk-generator#755](https://github.com/openfga/sdk-generator/issues/755)
- Supersedes: N/A

# Summary
[summary]: #summary

The OpenFGA SDKs that authenticate with OAuth 2.0 client credentials replace their access token inside an API call, once the token is within a fixed buffer before its expiry. If the token endpoint is unavailable at that moment, the call fails, although the SDK still holds a valid token.

The JS, Go, Python, Java and .NET SDKs would all change in the same way:

- The SDK stops using a token a short buffer before it expires, at most 30 seconds. It starts replacing the token at a configurable fraction of the time it can use it (default `0.8`, plus jitter). An API call starts this refresh but does not wait for it.
- If a refresh fails, the SDK keeps using the current token until it expires, and tries again at half the remaining time.
- Concurrent calls share a single token request.
- When a `401` says that the token was rejected, the SDK discards the token, gets a new one and resends the request once. A token the SDK received only moments ago, within an age guard of at most 30 seconds, is kept instead, and the `401` goes to the caller.

The client-credentials configuration gets three optional settings, in one group. Existing applications need no code change.

# Definitions
[definitions]: #definitions

- Client credentials: the OAuth 2.0 grant ([RFC 6749, section 4.4](https://datatracker.ietf.org/doc/html/rfc6749#section-4.4)) the SDKs use when they are configured with a client ID and secret. The SDK exchanges them for an access token at the token endpoint of the configured token issuer.
- Token exchange: one call to the token endpoint that returns a new access token, including the SDK's existing retries for that call.
- API call: one request from the SDK to the OpenFGA server, for example Check or Write, including the SDK's retries of that request.
- Lifetime: the `expires_in` value in a token exchange response, in seconds.
- Received at (`receivedAt`): the time the token exchange response arrives, read by the SDK.
- Buffer: `min(30 seconds, lifetime / 2)`. The SDK stops using a token this long before the lifetime ends.
- Usable lifetime: the lifetime minus the buffer.
- Expiry (`expiresAt`): the time at which the SDK stops using a token. It is `receivedAt` plus the usable lifetime.
- Age guard: `min(30 seconds, usable lifetime / 2)`. A token whose age, `now - receivedAt`, is at least 0 and below the age guard is kept when OpenFGA rejects it. A negative age means the machine's clock was set back after the token arrived, and such a token is not kept. See [Handling a 401](#handling-a-401).
- Refresh point (`refreshAt`): the time from which the SDK tries to replace a token that is still valid.
- Background refresh: a token exchange started by an API call that does not wait for it (Case 2).
- Case 1, Case 2 and Case 3: the three states an API call can find the token in.
  - Case 1 (fresh): the SDK holds a token and its refresh point has not been reached (`now < refreshAt`).
  - Case 2 (refresh due): the refresh point has been reached and the token has not expired (`refreshAt <= now < expiresAt`).
  - Case 3 (no usable token): the SDK holds no token, or its token has expired (`now >= expiresAt`). This is the case on the first call and after a token is discarded.
- Runway: the time left on the current token when the SDK first tries to replace it. A token endpoint outage that starts and ends within the runway causes no failed API call. If the token is still not replaced when it expires, the next call waits for a new one.

# Motivation
[motivation]: #motivation

## How the SDKs behave today

| | On `main` today |
|---|---|
| When a token is replaced | When an API call finds it inside a fixed buffer before expiry (300 seconds plus up to 300 seconds of jitter in JS, Python, Java and .NET, and a fixed 10 seconds in Go) |
| Where the token exchange runs | Inside that API call, which waits for it |
| If the token exchange fails | The API call fails, even when the cached token is still valid |
| Concurrent calls | They wait for one token exchange. If it fails, Go and Python do not share the failure and each waiting call makes its own token request in turn |
| A `401` from OpenFGA | The SDK returns the error and keeps the token cached until it expires |

## Problems with this behaviour

1. A short outage of the token endpoint fails API calls. Once a token is inside the buffer, every API call needs a new token before it is sent. The token the SDK already holds is still valid, but the SDK does not use it.
2. A fixed buffer does not suit every token lifetime. For a 24-hour token, the SDK first asks for a replacement 5 to 10 minutes before expiry (10 seconds in Go), which leaves little time to recover from a failure. For a 5-minute token, the buffer is at least as long as the token's life, so JS, Python, Java and .NET request a new token on every API call.
3. A rejected token keeps being sent. If OpenFGA answers `401`, the SDK returns the error and reuses the same token on the next call, until the token expires.

## Expected outcome

- A token endpoint outage that starts and ends within the runway causes no failed API call.
- With the defaults, a token is used for at least 80% of its usable lifetime before it is replaced. So when refreshes succeed, the SDK makes at most 1.25 token requests per usable lifetime (`1 / 0.8`), for example about 5 requests in 4 days for a 24-hour token.
- A `401` caused by a rejected token is retried once with a new token, unless the token was received within the age guard.
- All five SDKs behave the same way and offer the same settings.

# What it is
[what-it-is]: #what-it-is

Application developers who use client credentials are the ones affected. The API token method and the no-credentials method have no token to refresh, so nothing changes for them.

- Application code does not have to change. The defaults apply when the SDK is upgraded.
- The three optional settings sit in one group, `tokenRefreshConfig`, on each SDK's client-credentials configuration object, next to the client ID and secret. The SDK validates them when it creates the client.
- They cannot be set per request or at the top level of the client configuration. [Alternatives](#alternatives) explains why. Java is a partial exception, because it accepts a whole credentials object with a single request. [Where the changes land](#where-the-changes-land) describes what happens then.

## The settings

| Setting | What it does | Default | Accepted values |
|---|---|---|---|
| `tokenRefreshConfig.ratio` | The fraction of a token's usable lifetime after which the SDK starts trying to replace it | `0.8` | `0.5` to `0.9` |
| `tokenRefreshConfig.jitterRatio` | The upper bound of a random fraction added to the ratio, so that clients started together do not all refresh together. `0` turns jitter off | `0.1` | `0` to `0.4` |
| `tokenRefreshConfig.cutoffInSec` | After a failed background refresh, the SDK does not retry during the last this-many seconds of a token's life. `0` turns the cutoff off | `60` | A whole number of seconds, `0` or more. In Java and the Spring Boot starter, a `Duration` of whole seconds, `0` or more |

The ratio plus the jitter never passes `0.9`. If the two settings add up to more than that, the SDK draws the jitter from a smaller range, `0` to `0.9` minus the ratio, so refresh points stay spread over that range and do not collect at `0.9`. That is why the jitter stops at `0.4`. The lowest ratio is `0.5`, so a larger jitter could never be used in full. With a ratio of `0.9` there is no room left, and jitter has no effect.

The cutoff applies only to retries. The first background refresh of a token always starts at its refresh point. After a failed refresh the SDK tries again at half the remaining time, so each retry comes closer to the token's expiry. Without a limit the retries would follow each other ever faster in the token's last seconds. The cutoff stops them before that. With the default of 60, the SDK makes no retry in the last 60 seconds of a token's life. For example, if a refresh fails with 3 minutes left, the SDK retries with 90 seconds left. If that also fails, the next retry would come with 45 seconds left. That is inside the cutoff, so the SDK makes no further attempt and uses the token until it expires. The SDK checks the cutoff again when a call is about to start a retry. If no API call arrives until the token is inside the cutoff, the retry is not made either. With `0`, retries continue until the token expires.

The two ratios accept any number in their range, with no limit on decimal places. A limit would protect nothing that the range check does not, and checking decimal places on floating-point numbers is unreliable. A ratio that is not a number (NaN) is rejected, and so is a cutoff that is not a whole number.

## The settings in each SDK

| SDK | Group | Ratio | Jitter | Cutoff | Where |
|---|---|---|---|---|---|
| JS | `tokenRefreshConfig?: TokenRefreshConfig` | `ratio?: number` | `jitterRatio?: number` | `cutoffInSec?: number` | `credentials.config` |
| Go | `ClientCredentialsTokenRefreshConfig *TokenRefreshConfig` | `Ratio *float64` | `JitterRatio *float64` | `CutoffInSec *int` | `credentials.Config` |
| Python | `token_refresh_config: TokenRefreshConfiguration \| None` | `ratio: float \| None` | `jitter_ratio: float \| None` | `cutoff_in_sec: int \| None` | `CredentialConfiguration` |
| Java | `.tokenRefreshConfig(TokenRefreshConfig)` | `.ratio(Double)` | `.jitterRatio(Double)` | `.cutoff(Duration)` | `ClientCredentials` |
| .NET | `TokenRefreshConfig? TokenRefreshConfig` | `double? Ratio` | `double? JitterRatio` | `int? CutoffInSec` | `CredentialsConfig` |
| Spring Boot starter | `openfga.credentials.config.token-refresh-config` | `.ratio` | `.jitter-ratio` | `.cutoff` (a `Duration` of whole seconds, for example `60s`) | `OpenFgaProperties` |

- A setting that is not set uses its default, and leaving out the whole group means the defaults of all three settings (ratio, jitter ratio and cutoff). Go uses pointer fields for this, because in Go a number that is not set reads as `0`, and `0` is a valid value for the jitter and the cutoff.
- A value outside the accepted range makes client creation fail in all five SDKs, with the error that SDK already uses for an invalid configuration value. JS, Go and .NET already validate configuration when the client is created. Java and Python validate it on each API call today, so for them this check comes earlier than their existing ones. In Java, a credentials object passed with a single request cannot be checked when the client is created. The SDK checks it when that request is made, before it looks up the token, so an invalid value fails the request even when a token for those credentials is already stored.
- Python's sync and async clients share the same configuration and follow the same rules.
- Java takes the cutoff as a `java.time.Duration`, the type Java and Spring Boot use for lengths of time, so it is named `cutoff` without a unit. The Spring Boot starter binds `token-refresh-config.cutoff` to a `Duration`, so it accepts values such as `60s` or `1m`. The cutoff is whole seconds in every SDK, so Java and the Spring Boot starter reject a `Duration` with a part smaller than a second, such as `500ms` or `1.5s`.

### Example in JS

The other SDKs take the same three settings, under the names in the table above.

```javascript
const fgaClient = new OpenFgaClient({
  apiUrl: process.env.FGA_API_URL,
  credentials: {
    method: CredentialsMethod.ClientCredentials,
    config: {
      apiTokenIssuer: process.env.FGA_API_TOKEN_ISSUER,
      apiAudience: process.env.FGA_API_AUDIENCE,
      clientId: process.env.FGA_CLIENT_ID,
      clientSecret: process.env.FGA_CLIENT_SECRET,
      tokenRefreshConfig: { // optional, and so is each setting in it
        ratio: 0.5,         // default 0.8
        jitterRatio: 0.05,  // default 0.1
        cutoffInSec: 30,    // default 60
      },
    },
  },
});
```

## Example 1: a 1-hour token and a 9-minute outage

This example uses a ratio of `0.8` and a jitter of `0` to keep the times simple, and assumes API calls arrive continuously. The token endpoint is down from 12:47:00 to 12:56:00.

| Time | What happens |
|---|---|
| 12:00:00 | Token A arrives with an `expires_in` of 3600 seconds. The buffer is 30 seconds, so the usable lifetime is 3570 seconds. `expiresAt` is 12:59:30 and `refreshAt` is 12:47:36. Until 12:47:36 every call uses token A and no token request is made. |
| 12:47:36 | The next call is sent at once with token A and succeeds. The background refresh fails. 11 minutes 54 seconds remain, so the next attempt is at 12:53:33. |
| 12:53:33 | The endpoint is still down. The next call again uses token A and succeeds. The refresh fails. 5 minutes 57 seconds remain, so the next attempt is at 12:56:31.5. |
| 12:56:31.5 | The endpoint is back. The next call uses token A, and the background refresh stores token B (`expiresAt` 13:56:01.5, `refreshAt` 13:44:07.5). |

No API call failed or waited. Today, JS, Python, Java and .NET start replacing a token 5 to 10 minutes before it expires, because a random jitter of up to 5 minutes is added to a 5-minute buffer. Their calls would have started failing at some point between 12:50 (longest jitter) and 12:55 (no jitter) and kept failing until 12:56, which is 1 to 6 minutes of failed calls. Go would not have failed here, because its 10-second buffer starts at 12:59:50, after the endpoint was back.

## Example 2: a 5-minute token with the defaults

The buffer is 30 seconds, so the SDK uses the token for 270 seconds. The ratio puts the refresh point 216 to 243 seconds into the token's life, which leaves 27 to 54 seconds. The first call after that point starts a background refresh and is sent with the current token. When the refresh succeeds, the token is replaced before it expires and no call waits. That is one token request every 3 minutes 36 seconds to 4 minutes 3 seconds. Today JS, Python, Java and .NET make one on every API call, and Go makes one every 4 minutes 50 seconds.

If that refresh fails, 27 to 54 seconds are left. Half of that is inside the 60-second cutoff, so the SDK does not retry. It uses the token until it expires, and the first call after that waits for a new token. To give a short-lived token room for a retry, lower the ratio or the cutoff. With a ratio of `0.5`, the refresh point is 135 to 162 seconds in, with 108 to 135 seconds left. With a cutoff of `30` as well, every token then gets a retry. **_This will be noted explicitly in the README.md of each SDK._**

## Example 3: a token that OpenFGA rejects

A token can be rejected before the SDK considers it expired, for example when OpenFGA's clock is ahead of the issuer's and reaches the token's expiry before the SDK does, or when OpenFGA no longer trusts the key that signed the token. OpenFGA answers `401` with the error code `invalid_claims`. If the token's age is at or above the age guard, the SDK discards it, gets a new one and resends the request once. The caller sees the result of the second attempt.

OpenFGA does not ask the issuer about each token (it does no token introspection). It checks a token's signature and claims itself, against the issuer's signing keys, which it [caches and refreshes every 48 hours](https://github.com/openfga/openfga/blob/a6d23adba6a686d94d337958816559acb191f4c1/internal/authn/oidc/oidc.go#L41-L42). A token signed with a key it has not seen makes it [fetch the keys sooner](https://github.com/openfga/openfga/blob/a6d23adba6a686d94d337958816559acb191f4c1/internal/authn/oidc/oidc.go#L199-L205), at most once a minute. So a token that the issuer revokes can still be accepted by OpenFGA, as long as its signing key is still trusted and its other checks pass. Revoking it at the issuer does not by itself make OpenFGA reject it.

If the token's age is below the age guard, the SDK keeps it and returns the `401`. A token the SDK has only just received can be rejected because its `iat` is still ahead of the server's clock, for example when the issuer's clock is ahead of the server's. OpenFGA [checks the token's `iat` with no leeway](https://github.com/openfga/openfga/blob/a6d23adba6a686d94d337958816559acb191f4c1/internal/authn/oidc/oidc.go#L98-L107), so such a token can be accepted a moment later, while a new token from the same issuer could be rejected in the same way. Keeping the token helps when OpenFGA's clock passes its `iat` while the SDK still holds it and it is still valid. How far the `iat` is still ahead of OpenFGA's clock when a request reaches OpenFGA depends on the clock difference, less the time that has passed since the issuer set the `iat`. That time can include the issuer's processing after it set the `iat`, the response's trip to the SDK and the API request's trip to OpenFGA. Processing before the issuer set the `iat` does not count. The age guard is separate from the buffer. For a token with `expires_in` of 60, the buffer is 30 seconds and the age guard is 15. Once the token's age reaches the age guard, the next rejection discards it and the request is resent once with another token, which may be rejected in the same way.

A `403` is handled as it is today. It means the token is valid but is not allowed to make that request, so a new token would not help. The SDK returns the error and keeps the token. A `401` that does not say the token was rejected is handled the same way. [Handling a 401](#handling-a-401) lists which `401` responses count.

## Runway by token lifetime

The table assumes the default jitter (0.1) and cutoff (60 seconds), and a buffer of 30 seconds. Each range is the time left before the SDK's expiry at the refresh point, when the first attempt starts. A failed attempt is retried at half the remaining time, unless that point falls inside the last 60 seconds. So an attempt that fails with 2 minutes or less left is not retried.

| Token lifetime | Ratio `0.8` (default) | Ratio `0.5` | Retry after a failed first attempt, at the default ratio |
| --- | --- | --- | --- |
| 24 hours | about 2.4 to 4.8 hours | about 9.6 to 12 hours | Yes |
| 1 hour | 5 min 57 s to 11 min 54 s | 23 min 48 s to 29 min 45 s | Yes |
| 30 minutes | 2 min 57 s to 5 min 54 s | 11 min 48 s to 14 min 45 s | Yes |
| 15 minutes | 1 min 27 s to 2 min 54 s | 5 min 48 s to 7 min 15 s | Depends on the jitter |
| 10 minutes | 57 s to 1 min 54 s | 3 min 48 s to 4 min 45 s | No |
| 5 minutes | 27 s to 54 s | 1 min 48 s to 2 min 15 s | No |

With the defaults, a token of 630 seconds (10.5 minutes) or less gets one attempt, and a token longer than 1,230 seconds (20.5 minutes) has room for a second one. Between the two it depends on the jitter. These figures count from the moment the first attempt fails, so an attempt that takes long to fail leaves less room.

# How it Works
[how-it-works]: #how-it-works

## Token state

The SDK keeps six values together: the access token, `receivedAt`, `refreshAt`, `expiresAt`, the age guard and whether the next attempt is a retry. It replaces them as one atomic update, so a reader always gets values that belong to the same token.

When a token exchange returns a token with lifetime `T`, and its response arrives at `receivedAt`:

- `buffer = min(30 seconds, T / 2)` and `usableLifetime = T - buffer`.
- `expiresAt = receivedAt + usableLifetime`.
- `refreshAt = receivedAt + usableLifetime * effectiveRatio`, where `effectiveRatio = tokenRefreshConfig.ratio + random(0, jitterRange)` is sampled once per token and `jitterRange = min(tokenRefreshConfig.jitterRatio, 0.9 - tokenRefreshConfig.ratio)`.
- The lifetime comes only from `expires_in` in the token exchange response. The SDK does not decode the access token or read its `exp` claim, even when the token is a JWT. OAuth treats an access token as opaque to the client ([RFC 6749, section 1.4](https://datatracker.ietf.org/doc/html/rfc6749#section-1.4)), and the JWT access-token profile says the client must not inspect it, because the issuer and the API may change the token's format at any time ([RFC 9068, section 6](https://datatracker.ietf.org/doc/html/rfc9068#section-6)). `expires_in` is the lifetime the token response defines ([RFC 6749, section 5.1](https://datatracker.ietf.org/doc/html/rfc6749#section-5.1)), in seconds from when the response was generated. The SDK adds it to its own clock when the response arrives, so `expiresAt` and every later check against it use the SDK's clock, and the SDK's own checks do not depend on the issuer's clock being right. `exp` is a time on the issuer's clock, so comparing it with the SDK's clock would be off by however far apart the two clocks are. In the client code that handles the token response, [golang.org/x/oauth2](https://github.com/golang/oauth2/blob/0f01e8215572819016fac21b005f5f32ba407798/internal/token.go#L79-L84), [Spring Security](https://github.com/spring-projects/spring-security/blob/79f5b605418f331839c63ade125f2e4ba15209fb/oauth2/oauth2-core/src/main/java/org/springframework/security/oauth2/core/endpoint/OAuth2AccessTokenResponse.java#L223-L232) and [Authlib](https://github.com/authlib/authlib/blob/804c9ccd1657c2e95c913acd1bf352595d5d905d/authlib/oauth2/rfc6749/wrappers.py#L1-L29) also take the expiry from `expires_in` and do not decode the access token. Using `expires_in` does not take OpenFGA's clock out of the picture. OpenFGA still checks `exp` against its own clock, and that clock can run ahead of the issuer's. The buffer keeps the SDK's expiry earlier than OpenFGA's only while that difference, together with the other causes in the `receivedAt` bullet below, stays under the buffer. A larger difference is left to the [`401` handling](#handling-a-401). OpenFGA's OIDC mode accepts only JWTs that carry `exp`, so reading `exp` would be possible with OpenFGA. Whether to do that is [Unresolved question 6](#unresolved-questions).
- `expires_in` is optional in [RFC 6749, section 5.1](https://datatracker.ietf.org/doc/html/rfc6749#section-5.1), and the five SDKs handle a response without it, or with `0`, in different ways today. This RFC does not change that. Each SDK keeps its current behaviour for a missing or zero `expires_in`, and one shared behaviour is tracked in [openfga/sdk-generator#755](https://github.com/openfga/sdk-generator/issues/755).
- `receivedAt` is the time the response arrives, read on the SDK's own clock. The SDK only measures a duration on that clock, `expires_in` seconds from `receivedAt`, so a constant difference between the SDK's clock and the server's does not move its expiry. Three things can still put the SDK's expiry after the moment OpenFGA treats the token as expired. The first is the time between the issuer setting the token's expiry and the response arriving, which includes the issuer's processing time and the network. The second is OpenFGA's clock running ahead of the issuer's, because the issuer sets the expiry on its clock and OpenFGA checks it on its own. The third is the SDK's clock being changed or drifting while the token is in use. OpenFGA allows no leeway when it checks a token's expiry, so without a buffer a call sent in that gap could get `401`. The buffer keeps the SDK's expiry before OpenFGA's as long as these together stay below the buffer. The [`401` handling](#handling-a-401) covers a token that still expires on the server first.
- The buffer is at most 30 seconds. That follows gRPC-Go, which [subtracts 30 seconds from a token's expiry](https://github.com/grpc/grpc-go/blob/v1.85.0/credentials/jwt/token_file_call_creds.go#L177-L179) before it caches it, to allow for clock skew and server processing time, and so stops using the token 30 seconds early. gRPC-Go has no age guard. It is the source for the buffer only. That costs a long-lived token almost nothing, under 1% of a 1-hour token's life. A fixed 30 seconds would take all of a 30-second token's life and most of a 60-second one's, so the buffer is at most half the lifetime, and every token keeps half its life for use.

| `expires_in` | Buffer | Usable lifetime | Age guard |
|---|---|---|---|
| 86400 (24 hours) | 30 s | 86370 s | 30 s |
| 300 (5 minutes) | 30 s | 270 s | 30 s |
| 60 | 30 s | 30 s | 15 s |
| 20 | 10 s | 10 s | 5 s |
| 5 | 2.5 s | 2.5 s | 1.25 s |

- `ageGuard = min(30 seconds, usableLifetime / 2)`. It has the same 30-second maximum as the buffer, so a token rejected for a small clock difference gets up to 30 seconds to become valid on the server before the SDK replaces it. For a reference point, Envoy's JWT filter allows [60 seconds of clock skew by default](https://www.envoyproxy.io/docs/envoy/latest/api-v3/extensions/filters/http/jwt_authn/v3/config.proto) when it checks `exp` and `nbf`. A short token cannot spend 30 seconds of its life waiting, so for a token that the SDK uses for less than a minute the age guard is half the usable lifetime. A 60-second token is used for 30 seconds and kept after a rejection for its first 15.
- All five SDKs read the time in UTC, never in local time, so a time zone or daylight-saving change does not move the refresh point. If the machine's clock is set back, the SDK can treat an expired token as valid. The [`401` handling](#handling-a-401) covers that. If the clock is set back to before the token's `receivedAt`, its age is negative, and a rejection discards it. [Alternatives](#alternatives) explains why the SDKs do not use a monotonic clock.
- `receivedAt`, `refreshAt` and `expiresAt` are instants in UTC. `buffer`, `usableLifetime` and the age guard are durations. The SDK computes all of them in the runtime's own time types, at the resolution those types have (for example milliseconds in JS and nanoseconds in Go), and does not round them to whole seconds. A value finer than that resolution is not kept exactly. Halving is done on durations, not on integer seconds, so a token with `expires_in` of 5 gets a buffer of 2.5 seconds, not 2 or 3. Rounding would be one more rule for every SDK to match, and it would change nothing a user can see.
- These derived values are not settings. The SDK computes them from `expires_in` and the clock, so this RFC adds no range check for them like the ones on the settings, and no new check on `expires_in`. A missing or zero `expires_in` is handled as each SDK handles it today, as described above. Errors that already happen stay, for example an `expires_in` too large for the runtime's date type, which fails the exchange like any other failure (see `runExchange` in the [pseudocode](#pseudocode)).

## On each API call

Every API call finds the token in one of three cases.

| Case | When | What the call does |
|---|---|---|
| Case 1 (fresh) | `now < refreshAt` | Uses the token. |
| Case 2 (refresh due) | `refreshAt <= now < expiresAt` | Uses the token straight away. If no token exchange is running, it also starts one in the background, unless that would be a retry inside the cutoff. The call does not wait for it. |
| Case 3 (no usable token) | First call, token discarded after a `401`, or `now >= expiresAt` | Waits for a token exchange, starting one if none is running. If the exchange fails, the call fails with the SDK's authentication error, as it does today. |

The SDK does nothing between calls. It has no timer, so an idle client makes no token requests and has nothing to stop when the application exits. Creating a client still makes no network call.

```mermaid
flowchart TD
    subgraph locked ["One step under the lock"]
        recheck{"Read the token again. Token state now?"}
        recheck -- "Case 1: another call has just stored a fresh token" --> pickL["Take the cached token for this call"]
        recheck -- "Case 2: refresh due" --> pick2["Take the cached token for this call"]
        pick2 --> late{"Is the next attempt a retry, with the token inside the cutoff?"}
        late -- "Yes" --> skip["Start nothing. Set refreshAt to expiresAt"]
        late -- "No" --> running{"Is a token exchange already running?"}
        running -- "No" --> bg["Start a background token exchange. Do not wait for it"]
        running -- "Yes" --> join2["Leave it running. Do not wait for it"]
        recheck -- "Case 3: no usable token" --> join3["Join the running token exchange or start one"]
    end
    subgraph check ["One step under the lock"]
        cached{"Is the sent token still the cached token?"}
        cached -- "Yes" --> young{"Is its age at least 0 and below the age guard?"}
        young -- "No" --> discard["Discard the cached token"]
    end
    call(["API call"]) --> state{"Is the token fresh (Case 1)? Read without the lock"}
    state -- "Yes" --> pick1["Take the cached token for this call"]
    state -- "No" --> recheck
    join3 --> wait["Release the lock and wait for that exchange"]
    wait --> got{"Token exchange succeeded?"}
    got -- "No" --> authErr(["Return the authentication error"])
    got -- "Yes" --> fetched["The exchange has already stored the new token. Take the fetched token for this call"]
    pick1 --> send["Send the request with this call's token"]
    pickL --> send
    bg --> send
    join2 --> send
    skip --> send
    fetched --> send
    send --> resp{"OpenFGA response?"}
    resp -- "Anything else" --> done(["Return the response or error"])
    resp -- "Token rejected" --> cached
    young -- "Yes" --> keep401(["Keep the token. Return the 401 error"])
    cached -- "No, another call discarded or replaced it" --> again["Get a token again, as any call does (Case 1, 2 or 3)"]
    discard --> again
    again --> got2{"Got a token?"}
    got2 -- "No, the token exchange failed" --> authErr
    got2 -- "Yes" --> resend["Resend the request once with that token"]
    resend --> resp2{"OpenFGA response?"}
    resp2 -- "Token rejected" --> err401(["Discard that token if it is still cached and its age is negative or has reached the age guard. Return the 401 error"])
    resp2 -- "Anything else" --> done
```

## When a token exchange ends

- It succeeds. In one atomic step, the SDK clears the record of the running exchange and stores the access token, `receivedAt`, `refreshAt`, `expiresAt` and the age guard together. Calls that were waiting then continue with the new token.
- It fails and the current token is still valid. In one atomic step, the SDK clears the record of the running exchange, keeps the token and moves `refreshAt` to half the remaining time: `now + (expiresAt - now) / 2`. The token's `expiresAt` and the settings do not change. A Case 2 call that started or joined this background exchange does not wait on it and does not receive the error. It uses the token it took. A Case 3 call waiting on the exchange does receive it. Normally none is waiting here, because a call waits only when it found no usable token, but one can be if the machine's clock was set back while the exchange ran, so the token that was expired when the call joined looks valid again. The step is always a halving, whatever `tokenRefreshConfig.ratio` is set to. If that point falls inside the last `tokenRefreshConfig.cutoffInSec` seconds, the SDK does not retry. It sets `refreshAt` to `expiresAt`, so calls keep using the token, without taking the lock, until it expires.
- It fails and there is no valid token. The SDK clears the record of the running exchange and leaves the token state as it is. Every call waiting on that exchange fails with the SDK's authentication error. The next call starts a new exchange.

A failure is a network error, a timeout, or an error response from the token endpoint after the SDK's usual retries for that request. The SDK treats them all the same way.

```mermaid
flowchart TD
    subgraph failStep ["One step under the lock: clear the record of the running exchange and back off"]
        valid{"Is the current token still valid?"}
        valid -- "Yes" --> room{"Does half the remaining time leave more than the cutoff?"}
        room -- "Yes" --> half["Keep the token and its expiresAt. Move this token's refreshAt to half its remaining time"]
        room -- "No" --> keep["Keep the token and its expiresAt. Set this token's refreshAt to its expiresAt, so no further background attempt is made for it"]
        valid -- "No" --> none["Leave the token state as it is"]
    end
    ended(["The token request ends, after its usual retries"]) --> ok{"Succeeded?"}
    ok -- "Yes" --> store["One step under the lock: clear the record of the running exchange and store the access token, receivedAt, refreshAt, expiresAt and age guard together"]
    store --> go(["End the exchange with the new token. Waiting calls continue with it"])
    ok -- "No" --> valid
    half --> quiet(["End the exchange with the error. Case 3 calls waiting on it get the authentication error. A Case 2 call that started or joined it does not wait on it, does not get the error and uses the token it took"])
    keep --> quiet
    none --> fail(["End the exchange with the error. Case 3 calls waiting on it get the authentication error. The next call starts a new exchange"])
```

## Pseudocode

The behaviour described as one language-neutral block. [In each runtime](#in-each-runtime) lists how each SDK implements it.

```
// Client credentials only. Kept per client:
//   token     { accessToken, receivedAt, refreshAt, expiresAt, ageGuard, isRetry }. Empty until the first exchange,
//             then always replaced as one atomic update.
//   exchange  the handle of the token exchange that is running, if any
//   lock      One lock per client. Every write to token or exchange is made under it.
//             A call that finds a fresh token takes no lock.
//             Nobody holds it while waiting for a network call.
//             Single-threaded runtimes (JS, Python async) need no lock.
// Words used below:
//   now       the current time in UTC, read each time it is used
//   handle    stands for one token exchange. It is created before the exchange
//             starts, and it ends once, with the new access token or with an error.
//   start f   begin f and return without waiting for it to finish.
//             f never runs inline while the caller holds the lock, because f takes
//             the lock itself when it ends. A worker thread or task may run it, or,
//             where the SDK allows it (Python sync, Case 3), the caller may run it on
//             its own thread after releasing the lock.
//             In JS, calling an async function runs it until its first await before
//             the call returns. So start may run part of f, and f may even end
//             there, for example by throwing before its first await.
//   wait for  pause until that handle ends, then receive its token or its error
//   on error  covers every way the work can stop early. That includes the exchange
//             itself being cancelled (in Python, CancelledError is not an Exception).

// Runs before every API request. Returns a token, or fails with the exchange's error.
getAccessToken():
    t = token                                       // first check, without the lock
    if t is not empty and now < t.refreshAt:        // Case 1: fresh
        return t.accessToken

    with lock:
        t = token                                   // second check, under the lock
        if t is not empty and now < t.refreshAt:    // Case 1: Valid token
            return t.accessToken
        if t is not empty and now < t.expiresAt:    // Case 2: refresh due
            if t.isRetry and retryInsideCutoff(t, now):
                // The retry became due inside the cutoff before a call could start it.
                // Start nothing; later calls stay on the path without the lock until expiry.
                deferRefreshUntilExpiry(t)
            else:
                startOrJoinExchange()               // not waited for
            return t.accessToken
        e = startOrJoinExchange()                   // Case 3: no usable token

    // Outside the lock. The caller gets the new token or the error.
    // A caller that cancels or times out stops only its own wait.
    return wait for e

// At most one exchange per client. Called with the lock held.
// Always returns the handle of the running exchange, or of the one it has just started.
startOrJoinExchange():
    current = exchange                              // the handle of the running exchange, if any
    if current is not empty:
        // Join it. The field is read under the lock, so the exchange cannot clear it
        // between this check and the return. Once the lock is released the exchange
        // may end and clear the field, but the caller holds the handle itself, which
        // still ends with the token or the error.
        return current
    e = new handle
    exchange = e                                    // recorded before the work starts
    start runExchange(e)
    // Return e, not the exchange field. The exchange can end before start returns,
    // for example a JS async function that throws before its first await. By then
    // it has already cleared the field, and its caller must still get the handle,
    // which has ended with the error.
    return e

// Started, not called: the caller does not wait for it, and releases the lock at once.
// It takes the lock itself only after the token request has ended, for a short step
// that clears the record and changes the token together. So no call can join an
// exchange whose result is already stored.
runExchange(e):
    try:
        // The existing token request and its retries, unchanged. Each attempt has a timeout.
        response   = request a token
        receivedAt = now                            // the response has just arrived
        with lock:
            // Store first. If storing fails, the record still holds e, so no other
            // exchange can start before the error path below retires e and backs off.
            storeNewToken(response, receivedAt)
            retire(e)
        end e with response.access_token
    on error:
        with lock:
            retire(e)
            backOff()
        // Case 3 calls are waiting on e and receive the error.
        // A Case 2 call did not wait, so it never sees it.
        end e with the error

// Called with the lock held. Clears the record only if it still holds this handle.
// runExchange calls it once, in the same step that stores the new token or backs off,
// so the record always holds e here. The check is a safeguard, so that clearing can
// never remove the record of a newer exchange.
retire(e):
    if exchange is e:
        exchange = empty

// Called with the lock held.
storeNewToken(response, receivedAt):
    T              = response.expires_in            // missing or 0: each SDK's current behaviour
    buffer         = min(30 seconds, T / 2)
    usableLifetime = T - buffer
    // Sampled once per token. The jitter range is cut to what fits below 0.9.
    jitterRange    = min(tokenRefreshConfig.jitterRatio, 0.9 - tokenRefreshConfig.ratio)
    effectiveRatio = tokenRefreshConfig.ratio + random(0, jitterRange)
    token = { response.access_token,
              receivedAt,
              refreshAt: receivedAt + usableLifetime * effectiveRatio,
              expiresAt: receivedAt + usableLifetime,
              ageGuard:  min(30 seconds, usableLifetime / 2),
              isRetry:   false }

// Whether a retry at the given instant is inside the cutoff.
retryInsideCutoff(t, retryAt):
    return t.expiresAt - retryAt <= tokenRefreshConfig.cutoffInSec

// Called with the lock held when no further background retry will be made for t.
deferRefreshUntilExpiry(t):
    token = { t.accessToken,
              t.receivedAt,
              refreshAt: t.expiresAt,
              expiresAt: t.expiresAt,
              t.ageGuard,
              isRetry: true }

// After a failed exchange. Called with the lock held.
backOff():
    t = token
    if t is empty or now >= t.expiresAt:
        return                                      // no valid token to keep
    // Keep the token and try again at half the remaining time.
    next = now + (t.expiresAt - now) / 2
    if retryInsideCutoff(t, next):
        deferRefreshUntilExpiry(t)
    else:
        token = { t.accessToken,
                  t.receivedAt,
                  refreshAt: next,
                  expiresAt: t.expiresAt,
                  t.ageGuard,
                  isRetry: true }

// Every API request.
sendToOpenFGA(request):
    accessToken = getAccessToken()
    response    = send(request, accessToken)        // existing retries for 429 and 5xx unchanged
    if not tokenRejected(response):
        return response                             // includes any other 401

    // The token was rejected. A token received within the age guard is kept, and
    // the 401 goes to the caller. An older one is discarded, and the call gets a new one.
    // The call waits for the token exchange (Case 3). If the exchange fails,
    // the call ends here with that authentication error.
    // If another call has already stored a new token, that token is used (Case 1).
    if not discardIfPastAgeGuard(accessToken):
        return response
    accessToken = getAccessToken()
    response    = send(request, accessToken)        // sent a second time, once
    if tokenRejected(response):
        discardIfPastAgeGuard(accessToken)          // the new token is normally still within its age guard
    return response                                 // a second rejection goes to the caller

// True only for a 401 that says the token itself was rejected.
// A 401 for any other reason keeps the token and goes to the caller.
tokenRejected(response):
    if response.status != 401:
        return false
    // OpenFGA's error codes for a token it does not accept. Its other 401 codes
    // (forbidden, bearer_token_missing, unauthenticated) keep the token.
    if response.body.code is invalid_claims or one of the auth_failed_invalid_* codes:
        return true
    // The RFC 6750 signal, which a gateway that checks the token may send.
    return response has a WWW-Authenticate Bearer header with error="invalid_token"

// Returns true when the request should be resent with another token.
discardIfPastAgeGuard(accessToken):
    with lock:
        t = token
        // Another call has already discarded or replaced the token that was sent.
        // A token stored since is kept, and the request can be resent with it.
        if t is empty or t.accessToken != accessToken:
            return true
        // The token was received within its age guard: keep it. A negative age means
        // the clock was set back after the token arrived, so the token is not kept.
        age = now - t.receivedAt
        if 0 <= age < t.ageGuard:
            return false
        token = empty
        return true
```

## What the SDK does in each situation

| Situation | What the SDK does |
|---|---|
| A background refresh fails, and half the remaining time leaves more than the cutoff | Keeps using the current token and tries again at half the remaining time. No API call is affected. |
| A background refresh fails, and half the remaining time leaves the cutoff or less | Keeps using the current token until it expires. It makes no further background attempt for that token. |
| The token exchange fails in Case 3 | Every call waiting on that exchange fails with the SDK's authentication error, as today. The next call starts a new exchange. |
| A `401` says the token was rejected, and the token was received within the age guard | Keeps the token and returns the `401` error. Nothing is resent and no token request is made. |
| A `401` says the token was rejected, and the token's age is at or above the age guard, or negative | Discards the token that was sent, waits for a new one and resends the request once. If the token exchange fails, the call returns the authentication error. If the resent request is rejected in the same way, the SDK returns the `401` error, and keeps the new token while it is within its age guard. |
| Any other `401`, a `403` or any other error | Keeps the token and handles the error as today. |
| A setting is outside its accepted values | Client creation fails with a validation error. In Java, credentials passed with a single request are checked when that request is made, and the request fails. |

## Concurrency rules

All six runtimes (Python has a sync and an async client) follow the same five rules.

1. A call that finds a fresh token takes no lock. Every change to the token, or to the record of the running exchange, is made under one lock per client, so all the values of a token always change together. They are one immutable object, and a change replaces the reference to it in a single step, so a call that reads without the lock gets one complete object, the old one or the new one. Go publishes the reference through `atomic.Pointer`, Java through an `AtomicReference`, .NET through a `volatile` field, and Python's sync client by rebinding one attribute. The SDK never holds the lock while it waits for a network call. JS and Python's async client run on one thread and need no lock.
2. A client runs one token exchange at a time. However many calls arrive at once, the client sends one token request. Calls in Case 2 return at once with the cached token. Calls in Case 3 wait on the same exchange. Before it starts an exchange, the client checks the token again under the lock (double-checked locking), so a call that read an old token just before an exchange finished does not start another.
3. Every token request has a timeout. In JS and Go, a token request made without a configured timeout has none today, so it gets a timeout of 10 seconds per attempt. Python, Java and .NET already apply a timeout to each attempt and keep it. Python uses its `timeout_millisec` setting (300 seconds by default), Java uses a 10-second read timeout, and .NET uses the timeout of its `HttpClient` (100 seconds by default, or that of the application's own `HttpClient`). Each SDK keeps its current retries for a token request unchanged, with the same retryable errors, retry count, back-off and handling of `Retry-After`. There is no deadline for the whole exchange, which is an [unresolved question](#unresolved-questions). The record of the running exchange is always cleared when it ends, so a token endpoint that never answers cannot block later exchanges for longer than its attempts and retries take. It is cleared in the same step that stores the new token or moves `refreshAt`. Otherwise a call whose token was rejected with `401` after its age guard could join the exchange that fetched that token and receive the token it had just discarded. An exchange is recorded before it can end, so the record is never left pointing at a finished exchange.
4. One caller giving up does not stop the exchange. If several calls are waiting for a token exchange and one of them is cancelled or times out, only that call stops waiting. The exchange continues and the other calls get its result.
5. Background errors stay inside the SDK. They do not surface as unhandled promise rejections, unobserved task exceptions or `asyncio` task exceptions that were never retrieved. A background refresh also leaves no timer or non-daemon thread behind, so the application can shut down without closing the client.

## In each runtime

Every runtime follows the pseudocode. They differ in how the exchange is started in the background and in how a waiting call waits for it.

| Runtime | How the background refresh runs | How waiting calls share the exchange |
|---|---|---|
| JS | The exchange is one shared promise. A Case 2 call starts it without awaiting it and attaches an error handler at once, so a failure is not an unhandled rejection | Waiting calls await the same promise. One of them cannot cancel it for the others |
| Go | One goroutine. Its context ignores every caller's cancellation, so no caller can stop it, and it has its own timeout, so it always ends | Each waiting call waits for whichever comes first: a channel that closes when the exchange ends, or the end of its own request context |
| Java | The JDK HTTP client's asynchronous send, so the SDK creates no thread and no executor. A Case 2 call gets back an already completed future that holds the current token, not the future of the exchange | One in-flight `CompletableFuture`. Each waiting call gets a copy, so cancelling the copy does not cancel the exchange |
| Python (async) | An `asyncio` task. The client keeps a reference to it, so it is not garbage-collected while it runs. The task clears the record in a `finally`, so a cancelled task clears it too, and a task that has already ended counts as no exchange. A done callback reads the task's exception, so a background refresh that fails with no caller waiting does not log `Task exception was never retrieved` | Waiting calls await the task through `asyncio.shield`, so cancelling one call does not cancel the task |
| Python (sync) | One short-lived daemon thread, which does not keep the interpreter from exiting. After a fork, the child process starts with a new lock and no running exchange (`os.register_at_fork`), because the thread that ran the exchange does not exist there | A `Future` shared by the waiting threads. Each thread takes it under the lock, releases the lock, then waits for its result. In Case 3, if no exchange is running, the first caller makes the token request on its own thread instead of starting one |
| .NET | One shared `Task`, started with `Task.Run`, so it runs on the thread pool and not on the caller's `SynchronizationContext`. The token exchange code uses `ConfigureAwait(false)` on its awaits, and the SDK's other code is unchanged. If the task fails, the SDK reads its exception, so the application does not get an unobserved task exception | The task runs with `CancellationToken.None`, so no caller can cancel it. Each waiting call waits on it with its own cancellation token, which ends only that call's wait. The wait uses `Task.WaitAsync` on .NET 8 and later, and `Task.WhenAny` on `netstandard2.0` and `net48`, which do not have it |

Three choices need a reason:

- In Go, `Token()` on the public `TokenSource` interface takes no context, and changing it would break existing code. It keeps its signature. The SDK's transport calls a new variant that takes the request's context, which is what lets a waiting call stop when its request is cancelled.
- Java adds no executor. An executor's threads have to be shut down, or they keep the JVM from exiting, and `OpenFgaClient` has no `close()` method (it is not `AutoCloseable`) in which to do that.
- The JS token code calls the SDK's own request helper and not the HTTP library, so it does not change if the SDK changes its HTTP library.

Only Python's async client changes its `close()`. There the refresh is an `asyncio` task, and it does not end when the HTTP session closes. It keeps retrying on the closed session, and it can still be pending when the event loop ends, which Python reports as a warning. So `close()` cancels the task and waits for it before it closes the session. Python's sync client and the .NET client also have a close or dispose method, and those do not change. A refresh in flight completes or fails by itself, and a failure stays inside the SDK. The Go, Java and JS clients have no such method and still need none.

## Handling a 401

The OAuth specifications allow for this. A server may expire a token early, so a client must not expect a token to stay valid for its whole lifetime ([draft 17 of OAuth 2.1, section 3.2.3](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-v2-1-17#section-3.2.3)). When a token is then rejected as invalid, [RFC 6750, section 3.1](https://datatracker.ietf.org/doc/html/rfc6750#section-3.1) lets the client request a new access token and retry the request.

- This applies only to client credentials, and only to a `401` that says the token was rejected. Two signals count.
  - The response body carries one of OpenFGA's error codes for a token it does not accept. Servers from v1.8.1 on send `invalid_claims` for every such token. Older servers send `auth_failed_invalid_bearer_token`, `auth_failed_invalid_issuer`, `auth_failed_invalid_audience` or `auth_failed_invalid_subject`.
  - The response has a `WWW-Authenticate` header with the `Bearer` scheme and `error="invalid_token"`. That is the signal [RFC 6750, section 3.1](https://datatracker.ietf.org/doc/html/rfc6750#section-3.1) defines. OpenFGA does not send it, but a gateway that checks the token in front of OpenFGA may.
- Any other `401` keeps the token and is returned as it is today, and so is a `403`. A new token would not help there.
  - OpenFGA sends three other error codes with a `401`, and none of them starts this path. `bearer_token_missing` means the request arrived without a token. `unauthenticated` means a pre-shared key did not match. `forbidden` means access control denied the call. The API documents `403` for that last case, and a server without the fix for [openfga/openfga#3435](https://github.com/openfga/openfga/issues/3435) answers `401`.
  - A gateway in front of OpenFGA can answer `401` for a reason of its own, such as a missing API key. Such a response has neither signal.
  - Streamed calls such as `StreamedListObjects` also do not match either signal today. OpenFGA returns `401` before any results, but the body nests gRPC code `16` under `error` instead of using the top-level error code, and there is no Bearer challenge ([OpenFGA's invalid-claims error path](https://github.com/openfga/openfga/blob/a6d23adba6a686d94d337958816559acb191f4c1/internal/authn/oidc/oidc.go#L44); see also [openfga/openfga#3435](https://github.com/openfga/openfga/issues/3435)). Whether to add a matcher or explicitly exclude streamed calls is [Unresolved question 7](#unresolved-questions).
- The SDK keeps a token it received within the age guard (see [Token state](#token-state)) and returns the `401` error, with no token request and no resend. The age is measured by the SDK as `now - receivedAt` when the `401` arrives. A token whose age is at or above the age guard is discarded, and so is one whose age is negative because the clock was set back after it arrived.
- The SDK discards the cached token only if it is still the token that was sent with the rejected request. If another call has already replaced it, the SDK keeps the new token, so parallel `401` responses cannot throw away a token that was just fetched.
- The call is then in Case 3, so it waits for the shared token exchange. If another call has already stored a new token, the call is in Case 1 instead and uses that token without waiting.
- If that token exchange fails, the call returns the SDK's authentication error and does not resend the request.
- Otherwise the SDK resends the request once. If the resent request is rejected in the same way, the SDK returns the `401` error. The new token is normally still within its age guard, so the SDK keeps it. A request is never resent twice. This resend is separate from the SDK's retries for `429` and `5xx`. It does not count against the retry limit (`maxRetry`), and it also happens when that limit is `0`. The first send and the resend each keep their own retries, so one API call sends at most `2 x (maxRetry + 1)` requests to OpenFGA.
- Resending is safe for writes as well as reads, because OpenFGA authenticates a request before it runs it. A request answered with `401` was not executed.
- A call that started in Case 3 has just fetched its token, so that token is usually still within its age guard when the `401` arrives. In that case the call returns the `401` and does not fetch another token. If the request took long enough for the token to reach its age guard, for example 15 seconds for a token with `expires_in` of 60, the same rule applies as for any other call, so the token is discarded and the request is resent once.

## Telemetry

The SDK counts every successful token exchange, in the foreground or in the background, in the existing `fga-client.credentials.request` counter, as it counts successful exchanges today.

All five SDKs get a new counter, `fga-client.credentials.request.failed`, for failed token requests, in the foreground or in the background. It is separate from `fga-client.credentials.request`, so the existing counter keeps its meaning. One increment is one exchange that ends without a token, after all of its retries. An attempt that fails and is then retried successfully adds nothing to it. This is the same per-exchange meaning as `fga-client.credentials.request`, which adds one for each exchange that returns a token.

A failed background refresh is logged once per exchange where the SDK already has a way to log. A failed foreground exchange is not logged, because the call that waited on it receives the error.

- Python logs a warning through its existing logger once per background exchange that ends without a token, with the error and the time left before the current token expires.
- JS calls `console.warn` with the error and the time left before the current token expires when the exchange ends without a token.
- Go, Java and .NET add no new log. Go and Java print only in a debug mode today, and .NET prints nothing, so these SDKs report a failed refresh through the counter only.

## Where the changes land

1. `sdk-generator` gets the default values and the name of the failed token request counter as shared constants, and the README section that documents the three new settings (`tokenRefreshConfig.ratio`, `tokenRefreshConfig.jitterRatio` and `tokenRefreshConfig.cutoffInSec`, described under [The settings](#the-settings)). The Java SDK names the cutoff `cutoff` and takes a `Duration`.
2. The token logic is written by hand in each of the five SDK repositories, with one pull request per SDK. Every SDK tests the scenarios listed under [Test scenarios](#test-scenarios) with a controlled clock.
3. The Spring Boot starter gets the three matching properties (`token-refresh-config.ratio`, `token-refresh-config.jitter-ratio` and `token-refresh-config.cutoff`, a `Duration`) once the Java SDK release is out.
4. The CLI and the Terraform provider pick up the new behaviour with the default settings when they update `go-sdk`.

In the Java SDK, credentials can also be passed with a single request, so one client can see several credentials objects. The SDK stores a separate token for each distinct combination of client ID, client secret, issuer, audience and scopes, and refreshes each token on its own. Each of those tokens has its own lock and its own running exchange. Where the pseudocode and the concurrency rules say "per client", in Java they apply per token, so a call never waits on an exchange that was started for different credentials. The ratio, jitter and cutoff settings are not part of that combination. If two credentials objects differ only in those three settings, they share one token, and it is refreshed with the settings of whichever was used first. Making the settings part of the combination would mean two tokens for the same identity. The Java README will document this.

## Test scenarios

Every SDK covers these with a clock the test controls.

1. Before the refresh point, calls use the cached token and make no token request.
2. At the refresh point, the call returns at once with the current token and one background exchange starts. Later calls use the new token.
3. The refresh point is sampled once per token and lies inside the jitter range.
4. The buffer is `min(30, expires_in / 2)` seconds. A token with `expires_in` of 3600, 60 and 20 gets a buffer of 30, 30 and 10 seconds, a usable lifetime of 3570, 30 and 10 seconds, and an age guard of 30, 15 and 5 seconds.
5. Expiry is measured from when the SDK received the token response, not from when it sent the request. With a token request that takes 5 seconds and `expires_in` of 3600, `expiresAt` is 3570 seconds after the response arrived.
6. A background refresh fails while the token is valid. No call fails, and the next attempt is at half the remaining time.
7. After a failed refresh, no retry starts inside the cutoff, and calls keep using the token until it expires. This includes a retry that falls due outside the cutoff when the first call after it comes inside the cutoff. That call starts no exchange. A first attempt that a call reaches only inside the cutoff still starts.
8. With no token or an expired one, the call waits. If the exchange fails, the call gets the authentication error and the next call starts a new exchange.
9. A background refresh is still running when the token expires. Calls made after expiry wait for that exchange and do not start another. If it succeeds they use the new token. If it fails they get the authentication error.
10. Many concurrent calls at the refresh point make one token request.
11. Many concurrent calls with no token make one token request and share its result or its error.
12. One waiting call is cancelled. The others still get the token.
13. A token request attempt that never answers times out. In JS and Go with no timeout configured, it times out after 10 seconds. In Python, Java and .NET, the existing timeout applies. The timed-out attempt is retried only if that SDK's current retry policy and configuration retry it. The exchange ends, and its record is cleared, only after its last attempt. Before then, a Case 3 call joins the running exchange and a Case 2 call uses the current token. After it, a call that needs an exchange can start a new one.
14. Token request retries are unchanged in each SDK. The same errors are retried, the same number of times, with the same back-off, and `Retry-After` is handled as today, for an exchange in the foreground and in the background.
15. A token exchange that fails before `start` returns (in JS, an async function that throws before its first await) still clears its record, and its handle ends with the error. A Case 3 call that started it gets the error, and the next call can start a new exchange at once. A Case 2 call that started it returns the current token, and the next attempt follows the usual back-off, at half the remaining time, or none inside the cutoff.
16. On a `401` that says a token at or above the age guard was rejected, the token is discarded, a new one is fetched and the request is resent once. Each signal is tested, an OpenFGA error code such as `invalid_claims` and the `WWW-Authenticate` header with `invalid_token`.
17. On a `401` that says a token within the age guard was rejected, the token is kept and the `401` is returned. No token request is made and nothing is resent. This covers a call that started in Case 3.
18. The age guard boundary. A `401` for a token whose age is exactly the age guard discards the token and resends once. A token with `expires_in` of 60 is kept on such a `401` until it is 15 seconds old, and discarded after that.
19. A token that OpenFGA rejects only because its `iat` is ahead of OpenFGA's clock is kept on the `401` while it is within its age guard. When OpenFGA's clock passes the `iat` while the token is still held and valid, a later call uses the same token and succeeds, with no extra token request. A rejection once the token's age has reached the guard discards it and resends once, as in test 16.
20. A token at or above its age guard is rejected, so the SDK discards it, gets a new token and resends the request. If the resent request is rejected too, that second `401` goes to the caller, the new token is kept while it is within its age guard, and nothing is sent a third time.
21. Parallel rejections of one token cause one exchange and do not discard a newer token.
22. A call whose token is rejected after its age guard does not rejoin the completed exchange that fetched that token, because that exchange cleared its record in the same step that stored the token. The test checks only this. If another call has since stored a newer valid token, the call may use it without starting another exchange.
23. A `403` keeps the token, and so does a `401` with neither signal, that is, with no OpenFGA error code for a rejected token (`invalid_claims` or an `auth_failed_invalid_*` code) and no `WWW-Authenticate` header with `Bearer` and `error="invalid_token"`. That covers a `401` with the code `forbidden`, `bearer_token_missing` or `unauthenticated`, and a `401` with no body and no such header. No token request is made and nothing is resent.
24. A ratio below `0.5` or above `0.9` is rejected, and so is a ratio that is not a number.
25. A jitter ratio below `0` or above `0.4` is rejected, and so is one that is not a number.
26. A cutoff below `0` is rejected. In JS and Python, where the type allows it, so is a cutoff that is not a whole number. In Java and the Spring Boot starter, a negative `Duration` is rejected, and so is any `Duration` that is not a whole number of seconds, such as `500ms` or `1.5s`.
27. The values at the ends of each range are accepted. These are a ratio of `0.5` and of `0.9`, a jitter ratio of `0` and of `0.4`, and a cutoff of `0`.
28. A setting that is left out uses its default, and leaving out the whole group uses the defaults of all three settings (ratio, jitter ratio and cutoff).
29. A ratio and a jitter ratio that add up to more than `0.9` are accepted, and the refresh point never passes `0.9` of the usable lifetime.
30. An invalid value fails when the client is created, with the error that SDK uses for an invalid configuration value. In Java, an invalid value in credentials passed with a single request fails that request.
31. A failed background refresh raises nothing in the application, and the process can exit without closing the client.
32. A token exchange that ends without a token, in the foreground or in the background, adds one to `fga-client.credentials.request.failed`, however many attempts it made, and nothing to `fga-client.credentials.request`. An exchange whose first attempt fails and whose retry succeeds adds one to `fga-client.credentials.request` and nothing to `fga-client.credentials.request.failed`. For a background exchange that ends without a token, Python logs a warning through its logger once per exchange with the error and the time left before the current token expires. JS calls `console.warn` with the error and the time left before the token expires once per exchange. A failed foreground exchange is not logged, because the call that waited on it receives the error. Go, Java and .NET log nothing new.
33. The resend after a rejected token still happens when `maxRetry` is `0`, and it does not use up the retry budget of either send.
34. At the refresh point, the issuer returns the access token the SDK already holds, with an `expires_in` equal to the time that token has left. The SDK stores it as a new token, with `receivedAt`, `refreshAt`, `expiresAt` and the age guard taken from that response. Calls keep sending it without waiting, and no call fails because of the refresh.
35. A token response without `expires_in`, or with `0`, is handled as that SDK handles it today.
36. Java: two credentials objects for different identities, passed with single requests, never share a token or a token exchange. Two credentials objects that differ only in their `tokenRefreshConfig` share one token, refreshed with the settings of the one used first.
37. Python async: `close()` cancels a running background refresh and waits for it. A cancelled exchange clears its record, so the next call starts a new one. A background refresh that fails with no caller waiting logs no `Task exception was never retrieved`.
38. Python sync: after a fork, the child process starts with a new lock and no running exchange.
39. Short tokens keep fractional durations. A token with `expires_in` of 5, received at 10.4 seconds on the test clock, gets a buffer of 2.5 seconds, a usable lifetime of 2.5 seconds, `expiresAt` at 12.9 seconds and an age guard of 1.25 seconds. With a ratio of `0.8` and a jitter ratio of `0`, `refreshAt` is at 12.4 seconds. None of these is rounded. A rejection at an age of 1.24 seconds keeps the token, and one at 1.25 seconds discards it.
40. A token response that the SDK cannot store, for example one whose `expires_in` is too large for the runtime's date type, fails the exchange like any other failure. The record of the exchange is cleared only in the step that backs off, so until then a Case 2 call starts no second exchange. The current token keeps its `expiresAt` and gets the usual back-off. SDKs where storing cannot fail skip this test.
41. The test clock is set back to before a token's `receivedAt`. A `401` that says the token was rejected discards it, a new token is fetched and the request is resent once, as in test 16.

# Migration
[migration]: #migration

The refresh itself is not a breaking change. It changes or removes no public API. The three settings are optional, and so are the three matching properties in the Spring Boot starter.

## What changes without any code change

- Tokens are requested at 80 to 90% of the usable lifetime, which is the lifetime minus a buffer of up to 30 seconds, instead of 5 to 10 minutes before expiry (10 seconds in Go). For a 24-hour token that is about 35 requests a month per always-on instance instead of about 30. For a token of 5 minutes or less, JS, Python, Java and .NET make one request per 80 to 90% of a usable lifetime instead of one per API call.
- A failed token exchange no longer fails an API call while the current token is valid.
- A `401` that says the token was rejected is retried once with a new token, unless the token was received within the age guard.

## Fixes that come with the rewrite of the token code

- In Go, the ratio and a buffer of up to 30 seconds replace the fixed 10-second buffer with no jitter. After a failed exchange, waiting calls no longer each send their own token request. A token request gets a 10-second timeout per attempt when the application has not passed an HTTP client with a timeout. Today such a request uses Go's default HTTP client, which has no timeout.
- In both Python clients, waiting calls no longer each send their own token request after a failed exchange. Expiry is no longer tracked in local time, which shifts by an hour at a daylight-saving change.
- Java samples jitter once per token. Today it draws a new random value on every API call, so a busy client refreshes soon after the token enters its last 10 minutes, and the jitter does little to spread refreshes out. Java also stops rounding expiry down to whole seconds, which no other SDK does.
- .NET samples jitter once per token, as Java does. It replaces the token and its expiry together. Today it writes them in two steps, and a call that reads between them sees a token with no expiry. An API call that is cancelled while it waits for a token stops waiting. Today it keeps waiting until the token exchange ends, because the SDK does not pass the call's cancellation token to the token code. Expiry uses UTC instead of local time. The token exchange no longer starts with `Task.Yield()`, which resumes on the caller's `SynchronizationContext` and can deadlock a `net48` or UI caller that blocks on `.Result`.
- JS token requests go through the SDK's HTTP client, with a 10-second timeout per attempt when no timeout is configured. Before, when the application did not pass its own HTTP client, token requests used a default client with no timeout. Token requests now also carry the SDK's `User-Agent`. They do not carry the default headers set in `baseOptions`. Those headers are meant for the OpenFGA API and can include a credential for a gateway in front of it, and the token issuer is usually a different server.

## The old buffer constants

The SDKs no longer use `TokenExpiryThresholdBufferInSec` and `TokenExpiryJitterInSec` (`TOKEN_EXPIRY_THRESHOLD_BUFFER_IN_SEC` and `TOKEN_EXPIRY_JITTER_IN_SEC` in Python and Java). The SDKs have never offered a way to configure these values, so removing the constants removes no setting. The proposal is to remove them in the release that ships this change (see [Unresolved Questions](#unresolved-questions)). Code that references them would stop compiling in Java and .NET and would fail to import in Python. The SDKs are pre-1.0, so this ships as a minor version.

# Drawbacks
[drawbacks]: #drawbacks

- Long-lived tokens are requested more often. For a 24-hour token, an instance that runs all month makes about 35 token requests at the default ratio and about 55 at `0.5`, against about 30 today. This matters where the token issuer meters or rate limits token requests. Short-lived tokens go the other way: one request per 80 to 90% of a usable lifetime instead of one per API call.
- Short-lived tokens get one attempt by default. With the default ratio and cutoff, a token that lives 630 seconds (10.5 minutes) or less gets a single background refresh attempt. If it fails, the token is used until it expires, and the next call waits for a new one. A token longer than 1,230 seconds (20.5 minutes) has room for a second attempt. Between the two it depends on the jitter, and the longer the token, the more likely a second attempt is. A token of 20.5 minutes or less needs a lower ratio or cutoff to be sure of a second attempt.
- A token used until it expires can still be rejected in its last moments. The buffer keeps the SDK's expiry up to 30 seconds before the issuer's, and OpenFGA allows no leeway when it checks a token's expiry. If the time the token response took to arrive, the amount by which OpenFGA's clock runs ahead of the issuer's and any setting back of the machine's clock add up to more than the buffer, a call sent just before the SDK's expiry can get `401`. The SDK then handles it as a rejected token (see [Handling a 401](#handling-a-401)). This happens only when the token was not replaced before it expired, because a refresh failed or because no call arrived after the refresh point. A short token has a smaller buffer, so for it a smaller delay is enough. Today the SDKs treat a token as expired 10 seconds early in Go and at least 5 minutes early in the others.
- The second attempt is slow on long-lived tokens. After a failed refresh, the next attempt comes at half the remaining time. For a 24-hour token at the default ratio that is 1.2 to 2.4 hours later, even if the token endpoint recovers after a minute. The current token stays valid throughout, so API calls are not affected.
- A Case 2 call that starts or joins a background refresh does not wait on it and never receives its error. It uses the token it took. Case 3 calls that are waiting on the same exchange do get the error. Normally no Case 3 call is waiting while the current token is still valid, because a call waits on an exchange only when it finds no usable token. One can be waiting if the machine's clock was set back while the exchange ran, so that an expired token looks valid again (see [When a token exchange ends](#when-a-token-exchange-ends)). Today a failed token request fails an API call. With this change a failed background refresh normally fails none, so a wrong secret or an unreachable issuer can go unnoticed until the token expires, unless the application watches `fga-client.credentials.request.failed` or, in Python and JS, the log.
- A rejection that persists costs a little more than it does today. If OpenFGA keeps rejecting the token even when it is new, for example because the audience is wrong, calls made while the token is within its age guard send the request once and make no token request, as today. The first rejection after the age guard discards the token, gets a new one and resends the request. The new token is then kept for its own age guard. So a persistent rejection costs about one extra token request and one resend per age guard. That is at most once every 30 seconds for a long-lived token, and more often for a short one, for example every 15 seconds for a token with `expires_in` of 60 and every 5 seconds for one with `expires_in` of 20. Concurrent calls share token requests.
- A recently received token rejected by OpenFGA is not replaced while it is within its age guard. For example, OpenFGA may no longer trust the key that signed it. The SDK keeps the token and returns the `401`, so calls can continue to fail during the guard, which lasts at most 30 seconds and less for short-lived tokens. On a first rejection at or after the guard, the SDK discards the token if it is still cached and tries to resend the request with another token. The replacement can also be rejected.
- This also applies after a background refresh in Case 2. The previous token may still have hours left, but once the new token is stored, a rejection of the new token inside its age guard, because of `iat` skew or because OpenFGA has not yet fetched a new signing key, makes calls fail for up to 30 seconds. Today's SDKs have the same exposure at every refresh.
- A rejection that carries neither signal is not recovered. If a gateway or another service in front of OpenFGA checks the token itself and answers `401` in its own format, without the `WWW-Authenticate` header, the SDK cannot tell that the token was rejected. It returns the error and keeps the token, as it does today, until the token reaches its refresh point.
- Two valid tokens exist for longer. Getting a new token does not cancel the old one: the server accepts the old token until its own expiry. Today the SDK replaces a 24-hour token 5 to 10 minutes before it expires (10 seconds in Go), so both tokens are accepted for at most 10 minutes. With the default ratio it replaces the token after about 19.2 to 21.6 hours, so both are accepted for about 2.4 to 4.8 hours. No token lives longer than before. What changes is that a token the SDK has stopped using stays accepted for hours, which matters if that token has leaked, for example into a log.
- An idle client does not refresh. If no API call arrives between the refresh point and expiry, the next call waits for a token exchange, as a first call does today.
- An issuer that returns the same token again gives no runway. Some token endpoints, and caches in front of them, answer a token request with the token they issued earlier and the time it has left. The SDK stores that token again and sets the next refresh point inside the time that is left. With the defaults, the time left shrinks with each refresh, so the token requests come closer together, the last of them seconds apart. The count depends on jitter, request timing and how the endpoint rounds `expires_in`. Without jitter and with whole seconds, a 24-hour token costs about 13 extra token requests and a 1-hour token about 11. If the endpoint keeps returning the same token, it is replaced only when it expires, so the next call waits. The refreshes themselves fail no API call. Whether calls with that token succeed depends on OpenFGA still accepting it. A correct `expires_in` does not ensure that, because the signing key, the other claims or a clock difference can still lead to a `401`. The SDK stores each returned token as a new one, so its `receivedAt` and its age guard start again from that response. Today JS, Python, Java and .NET request a token on every API call once such a token is inside the buffer.
- There are six implementations to keep in step. The token logic is written by hand in each SDK, twice in Python, and the concurrency code differs per runtime.

# Alternatives
[alternatives]: #alternatives

- A configurable buffer in seconds would keep the refresh a fixed time before expiry and let developers set that time. One default cannot suit both a 5-minute and a 24-hour token, so many deployments would have to tune it, and a failed token exchange would still fail the API call.
- A timer in each client would refresh on a schedule whether or not the client is in use. Idle clients would keep requesting tokens they never use, and each client would hold a timer, thread or goroutine that has to be stopped. Applications that never close the client would leak it.
- Retrying a failed refresh every few seconds is what Envoy (every 2 seconds) and Kafka (every 10) do. That notices a recovery sooner, but it keeps sending requests to an endpoint that is already failing. Halving the remaining time sends few requests during an outage, at the cost of a slower second attempt (see [Drawbacks](#drawbacks)).
- A default ratio of `0.5` gives a 24-hour token 9.6 to 12 hours of runway instead of 2.4 to 4.8, for about 55 token requests a month per instance instead of about 35. The default is `0.8`, and `0.5` remains available as a setting.
- Reading the expiry from the token's `exp` claim would remove the small difference between the SDK's expiry and the issuer's. The client is not meant to read the access token ([RFC 6749, section 1.4](https://datatracker.ietf.org/doc/html/rfc6749#section-1.4), [RFC 9068, section 6](https://datatracker.ietf.org/doc/html/rfc9068#section-6)), and `exp` is a time on the issuer's clock, so the SDK's comparison would depend on its clock agreeing with the issuer's. The SDKs therefore use only `expires_in`. Whether to read `exp` anyway, given that OpenFGA accepts only JWTs that carry it, is [Unresolved question 6](#unresolved-questions).
- Taking the expiry from the time the token request is sent, and not from the time the response arrives, would keep a slow response from pushing the SDK's expiry past the issuer's. It would not cover OpenFGA's clock running ahead of the issuer's, or the SDK's clock being changed while the token is in use. OpenFGA allows no leeway on expiry, so a margin would still be needed for those. A buffer taken from the receive time covers the response time as well, up to its size, so one rule handles all three.
- Using a token until the full `expires_in` has passed, with no buffer, was the previous draft. If `expires_in` described the token's remaining life when the issuer sent it, and the clocks agreed, a response that took time to arrive would leave the SDK's expiry after the issuer's. If such a token was not replaced in time, a call sent in that gap could get a `401`.
- A monotonic clock, which only counts elapsed time, would ignore corrections to the machine's clock, but on some systems it stops while the machine is asleep, so an expired token could look valid afterwards. [`golang.org/x/oauth2`](https://github.com/golang/oauth2/commit/00dc70155e4c968f5afa403a799926838a4aa28f) compares expiry on the wall clock for that reason. Using a monotonic clock in only some of the SDKs would make them differ for no benefit, and with UTC only Python and .NET, which use local time today, have to change.
- Three separate settings next to the client ID and secret were the first draft. One group keeps them together, gives a later refresh setting a place, and matches the way JS, Go and Python group their retry settings.
- Treating every `401` as a rejected token was the first draft, and some client libraries do that, for example [google-auth for Python](https://github.com/googleapis/google-auth-library-python/blob/v2.48.0/google/auth/transport/__init__.py#L41-L46). With OpenFGA it would discard good tokens. A gateway can answer `401` for its own checks, and servers without the fix for [openfga/openfga#3435](https://github.com/openfga/openfga/issues/3435) answer `401` for a permission denial. Each such call would cost up to two token requests.
- Putting the settings on the client, or accepting them per request, was also considered. The settings only apply to client credentials, so they sit on that configuration object. A token is shared by every request made with the same credentials, so a per-request value would have no clear meaning.
- Doing nothing means a token endpoint outage keeps failing API calls while a valid token sits unused, and JS, Python, Java and .NET keep requesting a new token on every call when tokens live 5 minutes or less.

# Prior Art
[prior-art]: #prior-art

No standard says when a client should replace a token that is still valid. [RFC 6749](https://datatracker.ietf.org/doc/html/rfc6749), [RFC 6750](https://datatracker.ietf.org/doc/html/rfc6750), [RFC 9700](https://datatracker.ietf.org/doc/html/rfc9700), the [OAuth 2.1 draft](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-v2-1) and the [FAPI 2.0 Security Profile](https://openid.net/specs/fapi-security-profile-2_0-final.html) do not cover it. Open-source projects fall into two groups.

The first group refreshes at a fraction of the lifetime.

| Project | Refresh starts at | If the refresh fails |
|---|---|---|
| [Envoy](https://github.com/envoyproxy/envoy/blob/v1.40.2/source/extensions/http/injected_credentials/oauth2/token_provider.cc#L108-L162) credential injector (OAuth 2.0 client credentials) | 50% of `expires_in` | Keeps the token until expiry and retries every 2 seconds |
| [SPIRE](https://github.com/spiffe/spire/blob/v1.16.0/pkg/common/rotationutil/rotationutil.go#L97-L139) agent | 50%, with jitter | Returns the cached token if it has not expired |
| [Istio](https://github.com/istio/istio/blob/1.32.0/pilot/cmd/pilot-agent/options/options.go#L81-L91) workload certificates | 50%, with jitter | Istio's Envoy proxy keeps the previous certificate and asks again with a back-off |
| [cert-manager](https://github.com/cert-manager/cert-manager/blob/v1.21.3/pkg/util/pki/renewaltime.go#L125-L143) | Two thirds of the certificate's duration | Backs off from 1 hour up to 32 hours |
| [Linkerd](https://github.com/linkerd/linkerd2-proxy/blob/release/v2.374.0/linkerd/proxy/identity-client/src/certify.rs#L188-L203) proxy identity | 70% of the remaining validity | Waits 70% of what is left, with a 10-second floor |
| [Kubernetes kubelet](https://github.com/kubernetes/kubernetes/blob/v1.37.2/pkg/kubelet/token/token_manager.go#L172-L195) service account tokens | 80% of the lifetime, or after 24 hours if that comes first, with jitter | Returns the old token if it is still valid |
| [Apache Kafka](https://github.com/apache/kafka/blob/4.4.0/clients/src/main/java/org/apache/kafka/common/config/SaslConfigs.java#L82-L110) OAuth client | 80% plus up to 5% jitter, configurable from 50% to 100% | Keeps the old credential and retries every 10 seconds |
| [Flux](https://github.com/fluxcd/pkg/blob/e270089eb56404fcf3822b96bad2f423e9f45862/cache/token.go#L138-L157) token cache | 80%, capped at 1 hour | Returns the error |

The second group uses a fixed buffer before expiry: [`golang.org/x/oauth2`](https://github.com/golang/oauth2/blob/master/token.go) (10 seconds; the Go SDK's token code is derived from it), [Spring Security](https://github.com/spring-projects/spring-security/blob/main/oauth2/oauth2-client/src/main/java/org/springframework/security/oauth2/client/ClientCredentialsOAuth2AuthorizedClientProvider.java) (1 minute), [gRPC-Go](https://github.com/grpc/grpc-go/blob/v1.85.0/credentials/jwt/token_file_call_creds.go#L76-L118) JWT file credentials, which read a JWT from a file and take its expiry from the token's `exp`, not from a token exchange (refreshed in the background from 1 minute before a cached expiry that is 30 seconds before `exp`, and the cached token kept until that cached expiry if a refresh fails) and the [OpenTelemetry Collector](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.165.1/extension/oauth2clientauthextension/factory.go#L26-L30) `oauth2client` extension (5 minutes). The OpenFGA SDKs are in this group today.

This proposal follows the first group. Its default ratio matches Kubernetes, Kafka and Flux, and it keeps the current token after a failed refresh as Envoy, SPIRE, Kubernetes and Kafka do. It differs in how it retries: those projects retry within seconds or minutes, while this proposal waits half the remaining time. Linkerd is the one example of a proportional wait.

Some of these projects also stop using a token a fixed margin before it expires. gRPC-Go subtracts [30 seconds for clock skew and server processing time](https://github.com/grpc/grpc-go/blob/v1.85.0/credentials/jwt/token_file_call_creds.go#L177-L179), and Kafka keeps a [refresh buffer of 5 minutes by default](https://github.com/apache/kafka/blob/4.4.0/clients/src/main/java/org/apache/kafka/common/config/SaslConfigs.java#L104-L110) (`sasl.login.refresh.buffer.seconds`). This proposal's buffer follows gRPC-Go's 30 seconds, and is cut to half the lifetime for a token shorter than a minute.

# Unresolved Questions
[unresolved-questions]: #unresolved-questions

1. Should the old buffer constants be removed in the same release? These are the constants named under [Migration](#migration). No SDK lets an application change them, so removing them changes no behaviour. Application code can still read them by name in Java and .NET, where they are public, and in Python, where they can be imported. In JS they are reachable only through a deep import, and in Go they are internal. Code that reads them would stop compiling or importing. The proposal is to remove them in the release that ships this change. The alternative is to mark them deprecated in that release and remove them in a later one.
2. How should a failed background refresh be reported? No SDK has a counter for failed token requests today, because a failed token request has always failed an API call. Logging differs between the SDKs. Python uses the standard `logging` module. Go and Java print only in a debug mode. JS prints a console warning in one place, and .NET prints nothing.

   **Resolved.** A failed token exchange is counted in a new counter, `fga-client.credentials.request.failed`, in all five SDKs. One increment is one exchange that ends without a token, after all of its retries, which is the same per-exchange meaning as `fga-client.credentials.request` (see [Telemetry](#telemetry)). A warning is logged only where the SDK already has a logger: the `logging` module in Python and `console.warn` in JS. Go, Java and .NET get the counter only.
3. Should a call that starts in Case 3 use the `401` path? The `401` path exists for a cached token that was revoked, or that expired on the server before the SDK expected. A call in Case 3 has just fetched its token. If OpenFGA rejects that token, the proposal still discards it, fetches another and resends the request, although one more new token is unlikely to be accepted either. The alternative is to return the `401` straight away when the rejected token was fetched by the same call. A call that keeps getting `401` would then make one token request and send one request to OpenFGA, instead of two of each.

   **Resolved by the age guard.** A call that starts in Case 3 has just fetched its token, so the token is normally still within its age guard when the `401` arrives, and the SDK returns the `401` without another token request or a resend (see [Handling a 401](#handling-a-401)). Only a request that takes longer than the age guard discards the token and is resent once, as for any other call.
4. Should .NET token requests stop carrying the application's default headers? The .NET SDK sends token requests through the same HTTP client as API requests, so every header an application sets in `DefaultHeaders` is also sent to the token issuer. The other four SDKs send token requests with a short fixed set of headers and none of the application's. Default headers are meant for the OpenFGA API and can include a credential for a gateway in front of it. The proposal is that .NET token requests keep the `User-Agent` and drop the rest, in the release that ships this change. An application that relies on one of those headers reaching the token issuer would have to change. The alternative is to leave .NET as it is and decide this outside this RFC.
5. Should a token exchange have an overall deadline? Each attempt has a timeout, but an exchange also includes the SDK's retries and the waits between them, and those waits follow `Retry-After` where the SDK honours it. An issuer that answers slowly, or asks the client to wait, can therefore hold Case 3 calls for a long time. This RFC keeps each SDK's retries as they are and sets no overall deadline until this is decided.
   - For a deadline: it bounds how long a Case 3 call can wait on one exchange, whatever the SDK's retry settings are. It gives one worst-case wait that can be documented the same way in all five SDKs. It clears the record of the running exchange sooner, so a later call can start a fresh exchange instead of waiting on one that is stuck in retries.
   - Against a deadline: an exchange that ends before the issuer's `Retry-After` has passed lets the next call start a new exchange sooner than the issuer asked, which adds load to an issuer that is already slow or struggling. A default short enough to help a fast issuer can cut off a slow one that would have answered. It is one more value to choose, and it overlaps with the per-attempt timeout and each SDK's retry count, so the three have to be documented together.
6. Should the SDK decode the access token and take its expiry from the `exp` claim? This RFC takes the expiry from `expires_in` only (see [Token state](#token-state)). The question is whether the way OpenFGA checks tokens makes `exp` a usable source.
   - What OpenFGA accepts. OpenFGA has three authentication methods, `none`, `preshared` and `oidc` ([run.go](https://github.com/openfga/openfga/blob/a6d23adba6a686d94d337958816559acb191f4c1/cmd/run/run.go#L558-L569)). Only `oidc` uses tokens from a token exchange. Preshared keys are fixed and have no expiry to track. In `oidc` mode OpenFGA parses the bearer token as a JWT signed with RS256, requires the `exp` claim, checks `iat` when the token has one, and checks the audience and the issuer ([oidc.go](https://github.com/openfga/openfga/blob/a6d23adba6a686d94d337958816559acb191f4c1/internal/authn/oidc/oidc.go#L98-L134)). Every token OpenFGA accepts in this mode therefore carries `exp`. `exp` is an absolute time, in seconds since 1970-01-01 UTC ([RFC 7519, sections 2 and 4.1.4](https://datatracker.ietf.org/doc/html/rfc7519#section-4.1.4)), and the JWT access-token profile makes it required ([RFC 9068, section 2.2](https://datatracker.ietf.org/doc/html/rfc9068#section-2.2)).
   - For reading `exp`: it is the expiry OpenFGA checks, and it does not move when the token response is slow to arrive, so the SDK's expiry would not end up later than the issuer's.
   - Against reading `exp`:
     - [RFC 9068, section 6](https://datatracker.ietf.org/doc/html/rfc9068#section-6) says: "The client MUST NOT inspect the content of the access token: the authorization server and the resource server might decide to change the token format at any time (for example, by switching from this profile to opaque tokens); hence, any logic in the client relying on the ability to read the access token content would break without recourse."
     - `exp` is a time on the issuer's clock. The SDK would compare it with its own clock, so a difference between the SDK's clock and the issuer's would move the SDK's refresh point and expiry. With `expires_in` that difference does not matter.
     - Each of the five SDKs would need base64url and JSON decoding of the token, and a fallback to `expires_in` when the token is not a JWT or has no `exp`, so both paths would have to be kept and tested.
     - A gateway in front of OpenFGA may accept other token types. A reverse proxy or API gateway can check its own kind of token, for example an opaque token that it looks up at the issuer (token introspection), and then forward the request to OpenFGA with a preshared key or with no authentication. The SDK's token would then not be a JWT. We have not checked any real deployment that does this.
     - It changes only how the SDK learns when the token expires. Everything else in this design is still needed:
       - Refresh ratio and jitter. They decide when, before expiry, the SDK starts a new exchange, and spread instances apart so they do not all refresh at once. `exp` gives the same end point that `expires_in` gives, so the SDK still has to choose a point before it.
       - The buffer. OpenFGA compares `exp` with its own clock. If OpenFGA's clock runs ahead of the SDK's, OpenFGA rejects the token before the SDK thinks it has expired. Reading `exp` does not change OpenFGA's clock, so the SDK still has to stop using the token a little early.
       - `401` handling. OpenFGA can reject a token that has not expired, for example after the issuer's signing keys change. `exp` says nothing about that, so the SDK still has to discard a rejected token and get a new one.
       - Locking and the single shared exchange. Many calls can find the token due at the same moment. Where the expiry comes from does not change that, so they still have to share one exchange.
       - Back-off. A refresh can fail while the current token is still valid. The SDK still has to wait before trying again, whichever field gave the expiry.
       - The `expires_in` fallback. A token that is not a JWT, or has no `exp`, still needs `expires_in`, so the SDK would keep both ways of finding the expiry.
   - Practice in other libraries. In the client code that handles the token response, the following libraries take the expiry from `expires_in` and do not decode the access token. What each does without `expires_in` differs:
     - [golang.org/x/oauth2](https://github.com/golang/oauth2/blob/0f01e8215572819016fac21b005f5f32ba407798/internal/token.go#L79-L84) sets the expiry to the current time plus `expires_in`, for JSON and [form-encoded](https://github.com/golang/oauth2/blob/0f01e8215572819016fac21b005f5f32ba407798/internal/token.go#L297-L301) responses. Without `expires_in`, or with `0`, the expiry stays unset and the token is [never treated as expired](https://github.com/golang/oauth2/blob/0f01e8215572819016fac21b005f5f32ba407798/token.go#L138-L148).
     - [Spring Security](https://github.com/spring-projects/spring-security/blob/79f5b605418f331839c63ade125f2e4ba15209fb/oauth2/oauth2-core/src/main/java/org/springframework/security/oauth2/core/endpoint/OAuth2AccessTokenResponse.java#L223-L232) sets the expiry of a client credentials token to the time the response is processed plus `expires_in`. A missing `expires_in` [is read as `0`](https://github.com/spring-projects/spring-security/blob/79f5b605418f331839c63ade125f2e4ba15209fb/oauth2/oauth2-core/src/main/java/org/springframework/security/oauth2/core/endpoint/DefaultMapOAuth2AccessTokenResponseConverter.java#L86-L88), which gives an expiry 1 second after that time, and the [default clock skew of 60 seconds](https://github.com/spring-projects/spring-security/blob/79f5b605418f331839c63ade125f2e4ba15209fb/oauth2/oauth2-client/src/main/java/org/springframework/security/oauth2/client/ClientCredentialsOAuth2AuthorizedClientProvider.java#L48) in the [expiry check](https://github.com/spring-projects/spring-security/blob/79f5b605418f331839c63ade125f2e4ba15209fb/oauth2/oauth2-client/src/main/java/org/springframework/security/oauth2/client/ClientCredentialsOAuth2AuthorizedClientProvider.java#L100-L103) then makes the next call fetch a new token.
     - [Authlib](https://github.com/authlib/authlib/blob/804c9ccd1657c2e95c913acd1bf352595d5d905d/authlib/oauth2/rfc6749/wrappers.py#L1-L29) sets `expires_at` to the current time plus `expires_in`, and uses an `expires_at` sent by the server as given. With neither, `is_expired` returns no answer and [`ensure_active_token`](https://github.com/authlib/authlib/blob/804c9ccd1657c2e95c913acd1bf352595d5d905d/authlib/oauth2/client.py#L388-L392) treats the token as active.
     - [oauthlib](https://github.com/oauthlib/oauthlib/blob/179287a5f9067aac7b1c0d71c4c5e083ccbf58f2/oauthlib/oauth2/rfc6749/parameters.py#L474-L527) sets its internal expiry to the current time plus `expires_in`, or uses an `expires_at` sent by the server. With neither, [`add_token`](https://github.com/oauthlib/oauthlib/blob/179287a5f9067aac7b1c0d71c4c5e083ccbf58f2/oauthlib/oauth2/rfc6749/clients/base.py#L215-L216) does not check expiry.
     - [openid-client](https://github.com/panva/openid-client/blob/7b4cefd10a175d2d44eadfc65f96967875941af8/src/index.ts#L2188-L2224) offers an `expiresIn()` helper that counts down from the time the response was processed plus `expires_in`, and returns `undefined` without it. It does not cache tokens or decide when to refresh.
     - [oauth4webapi](https://github.com/panva/oauth4webapi/blob/71dcfe26a3d361bb958fd5909dbf88747b605f38/src/index.ts#L3823-L3829) parses and checks `expires_in` in the token response and leaves the expiry to the application.

     Authlib and oauth4webapi also contain code for an API to validate the JWT access tokens it receives ([Authlib](https://github.com/authlib/authlib/blob/804c9ccd1657c2e95c913acd1bf352595d5d905d/authlib/oauth2/rfc9068/token_validator.py), [oauth4webapi](https://github.com/panva/oauth4webapi/blob/71dcfe26a3d361bb958fd5909dbf88747b605f38/src/index.ts#L6486-L6491)). That is the receiving server reading the token, not the client reading its own.
   - Code that does decode a JWT for its expiry:
     - Keycloak's browser adapter, keycloak-js, [decodes the access token](https://github.com/keycloak/keycloak-js/blob/be42d6adf8477153e9170dcdb98ec198f2c27a54/lib/keycloak.js#L1872-L1873). It estimates the difference between the browser's clock and the server's from the token's `iat` and the local time halfway through the token request ([lines 1591-1599](https://github.com/keycloak/keycloak-js/blob/be42d6adf8477153e9170dcdb98ec198f2c27a54/lib/keycloak.js#L1591-L1599) and [1880-1881](https://github.com/keycloak/keycloak-js/blob/be42d6adf8477153e9170dcdb98ec198f2c27a54/lib/keycloak.js#L1880-L1881)), and judges expiry from `exp` corrected by that difference ([`isTokenExpired`](https://github.com/keycloak/keycloak-js/blob/be42d6adf8477153e9170dcdb98ec198f2c27a54/lib/keycloak.js#L1531-L1552)). It does not use `expires_in` for this. It is the adapter for tokens from the Keycloak server.
     - gRPC-Go's JWT file credentials [decode `exp`](https://github.com/grpc/grpc-go/blob/v1.85.0/credentials/jwt/file_reader.go#L91-L117) because they read a JWT from a file, where there is no token response and no `expires_in`. They are not an OAuth token exchange.
     - The [Kubernetes client](https://github.com/kubernetes/client-go/blob/96596e7a999d6a7b10f037ee1eabe384c4dd91a2/plugin/pkg/client/auth/oidc/oidc.go#L332-L351) decodes `exp` from the ID token, which it [sends as its bearer token](https://github.com/kubernetes/client-go/blob/96596e7a999d6a7b10f037ee1eabe384c4dd91a2/plugin/pkg/client/auth/oidc/oidc.go#L196-L226), not from an access token. OpenID Connect requires the client to validate the ID token, including `exp` ([OpenID Connect Core, section 3.1.3.7](https://openid.net/specs/openid-connect-core-1_0.html#IDTokenValidation)), because the ID token is addressed to the client. A client credentials exchange returns no ID token, so that case does not apply to the SDKs.
   - Among other authorization services, the [SpiceDB client](https://github.com/authzed/grpcutil/blob/9968d92209a5ad66cb24b0f42f0cdb4f2f930ee7/dial_opts.go#L133-L141) sends a fixed key it is given and has no token exchange.
   - The proposal is to keep `expires_in` only. The alternative is to read `exp` when the token is a JWT that carries it, and fall back to `expires_in` otherwise.
7. Should streamed calls use `401` recovery? On OpenFGA's streamed path, an authentication failure returns HTTP `401` before any results, but the body is wrapped as `{"error":{"code":16,"message":"invalid claims","details":[]}}`, with no top-level error code or Bearer challenge. Code `16` is shared by `invalid_claims`, `unauthenticated`, `bearer_token_missing` and `forbidden`, including access-control denials ([openfga/openfga#3435](https://github.com/openfga/openfga/issues/3435); [OpenFGA's invalid-claims error path](https://github.com/openfga/openfga/blob/a6d23adba6a686d94d337958816559acb191f4c1/internal/authn/oidc/oidc.go#L44)).
   - For matching the exact nested message: it could let a streamed request with an invalid token recover, and authentication fails before any results are returned. Against it: message text is not a stable API signal. Java discards the error body on its streaming path ([streaming handler](https://github.com/openfga/java-sdk/blob/48b74fdd5bda85ffce5990aef1b777e4f254ccc8/src/main/java/dev/openfga/sdk/api/BaseStreamingApi.java#L75-L83)), so matching the message would require a change there. In JavaScript's Node path, a [streamed request](https://github.com/openfga/js-sdk/blob/8830a6c2b0b786e1d2722984e0fcf41a9a607137/common.ts#L543-L552) asks Axios for a stream, and [Axios supplies the error body as a stream](https://github.com/axios/axios/blob/335e2f8464f58a3ab485486b8d6964fea3e3f30a/lib/adapters/http.js#L1340-L1377). Matching the nested message would require reading and parsing it. The SDK's [status-based `401` handling](https://github.com/openfga/js-sdk/blob/8830a6c2b0b786e1d2722984e0fcf41a9a607137/common.ts#L220-L222) is shared by streamed and [non-streamed](https://github.com/openfga/js-sdk/blob/8830a6c2b0b786e1d2722984e0fcf41a9a607137/common.ts#L352-L364) requests; response headers are [already exposed on the error](https://github.com/openfga/js-sdk/blob/8830a6c2b0b786e1d2722984e0fcf41a9a607137/errors.ts#L336-L342) and can be checked without reading the stream.
   - For explicitly excluding streamed calls: it avoids depending on message text and avoids retrying non-token failures that share code `16`. Against it: a streamed call that gets this `401` will keep the token and return the error until normal refresh or another call replaces the token.
   - **PROPOSED, not decided:** exclude streamed calls from `401` recovery explicitly. Do not match code `16` or the nested message. If this proposal is accepted, add a test that a streamed `401` with this body keeps the token and is not resent.
