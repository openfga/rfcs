# Meta
[meta]: #meta
- Name: Preemptive background token refresh in the OpenFGA SDKs
- Start Date: 2026-11-24
- Author(s): [@cluelessno1](https://github.com/cluelessno1)
- Status: Approved
- RFC Pull Request: https://github.com/openfga/rfcs/pull/42
- Relevant Issues: [openfga/java-sdk#388](https://github.com/openfga/java-sdk/issues/388), [openfga/java-sdk#389](https://github.com/openfga/java-sdk/pull/389), [openfga/openfga#3435](https://github.com/openfga/openfga/issues/3435), [openfga/sdk-generator#755](https://github.com/openfga/sdk-generator/issues/755)
- Supersedes: N/A

# Summary
[summary]: #summary

Currently the OpenFGA SDKs that authenticate with OAuth 2.0 client credentials replace their access token inside an API call, once the token is within a fixed buffer before its expiry. If the token endpoint is unavailable at that moment, the call fails, although the SDK still holds a valid token.

To fix this problem, the JS, Go, Python, Java and .NET SDKs would all change in the same way:

- The SDK stops using a token a short buffer before it expires, at most 30 seconds. It starts replacing the token at a configurable fraction of the time it can use it (default `0.8`, plus jitter). An API call starts this refresh but does not wait for it.
- If a refresh fails, the SDK keeps using the current token until it expires, and makes a refresh retry at half the remaining time.
- Concurrent calls share a single token request.
- When a `401` arrives, the SDK discards the token, gets a new one and resends the request once. A token the SDK received only moments ago, within an age guard of at most 5 minutes, is kept instead, and the `401` goes to the caller.

The client-credentials configuration gets one optional setting, `tokenRefreshRatio`. Existing applications need no code change, unless they refer to the old buffer constants (see [The old buffer constants](#the-old-buffer-constants)).

# Definitions
[definitions]: #definitions

- Client credentials: the OAuth 2.0 grant ([RFC 6749, section 4.4](https://datatracker.ietf.org/doc/html/rfc6749#section-4.4)) the SDKs use when configured with a client ID and secret. The SDK exchanges them for an access token at the token endpoint of the configured token issuer.
- Token exchange: the calls to the token endpoint that get a new access token, including their request retries. It ends with a token or an error.
- API call: one request from the SDK to the OpenFGA server, for example Check or Write, including its request retries.
- Request retry: the SDK's existing retry of one HTTP request that fails with `429`, `5xx` or a network error. It applies to API calls and to token requests, and this proposal does not change it.
- `401` resend: the one resend of an API call with a new token after a `401`. It is not a request retry, and it does not count against `maxRetry`.
- Refresh retry: a new background token exchange that the SDK starts after a failed background refresh, at half the remaining time. The cutoff can stop it.
- Lifetime: the `expires_in` value in a token exchange response, in seconds.
- Received at (`receivedAt`): the time the SDK reads the token exchange response.
- Buffer: `min(30 seconds, lifetime / 2)`. The SDK stops using a token this long before the lifetime ends.
- Usable lifetime: the lifetime minus the buffer.
- Expiry (`expiresAt`): the time at which the SDK stops using a token, `receivedAt` plus the usable lifetime.
- Age guard: `min(5 minutes, usable lifetime / 2)`. A token's age is `now - receivedAt`. When OpenFGA rejects a token, the SDK keeps it if `0 <= age < age guard`. A negative age means the machine's clock was set back after the token arrived, and the token is not kept. See [Handling a 401](#handling-a-401).
- Refresh point (`refreshAt`): the time from which the SDK tries to replace a token that is still valid.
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
| Concurrent calls | They wait for one token exchange. If it fails, Go and Python do not share the failure and each waiting call makes its own token request |
| A `401` from OpenFGA | The SDK returns the error and keeps the token cached until it expires |

## Problems with this behaviour

1. A short outage of the token endpoint fails API calls. Once a token is inside the buffer, every API call needs a new token before it is sent, although the token the SDK holds is still valid.
2. A fixed buffer does not suit every token lifetime. For a 24-hour token, the SDK first asks for a replacement 5 to 10 minutes before expiry (10 seconds in Go), which leaves little time to recover from a failure. For a 5-minute token, the buffer is at least as long as the token's life, so JS, Python, Java and .NET request a new token on every API call.
3. A rejected token keeps being sent. If OpenFGA answers `401`, the SDK returns the error and reuses the same token on the next call, until the token expires.

## Expected outcome

- A token endpoint outage that starts and ends within the runway causes no failed API call.
- With the defaults, a token is used for at least 80% of its usable lifetime before it is replaced. So when refreshes succeed, the SDK makes at most 1.25 token requests per usable lifetime (`1 / 0.8`), for example about 5 requests in 4 days for a 24-hour token.
- A `401` is resent once with a new token, unless the token was received within the age guard.
- All five SDKs behave the same way and offer the same setting.

# What it is
[what-it-is]: #what-it-is

Application developers who use client credentials are the ones affected. The API token method and the no-credentials method have no token to refresh, so nothing changes for them.

- Application code does not have to change, unless it refers to the old buffer constants. The defaults apply when the SDK is upgraded.
- The optional `tokenRefreshRatio` setting sits on each SDK's client-credentials configuration object, next to the client ID and secret. The SDK validates it when it creates the client.
- It cannot be set per request or at the top level of the client configuration. [Alternatives](#alternatives) explains why.

## The settings

| Setting | What it does | Default | Accepted values |
|---|---|---|---|
| `tokenRefreshRatio` | The fraction of a token's usable lifetime after which the SDK starts trying to replace it | `0.8` | `0.5` to `0.9` |

The jitter is not a setting. The SDK adds a random fraction to the ratio, so that clients started together do not all refresh together. The fraction is drawn once per token from `0` up to but not including `0.1`. The refresh point never passes `0.9` of the usable lifetime, so for a ratio above `0.8` the fraction is drawn from a smaller range, from `0` up to but not including `0.9` minus the ratio (for a ratio of `0.85`, from `0` up to `0.05`), so refresh points do not collect at `0.9`. A ratio of `0.9` leaves no room, so it gets no jitter.

The cutoff applies only to refresh retries. The first background refresh of a token always starts at its refresh point. After a failed refresh the SDK makes a refresh retry at half the remaining time, and the cutoff stops these refresh retries from following each other ever faster in the token's last seconds. The cutoff is not a setting. The SDK works it out once for each token as `max(15 seconds, min(60 seconds, usable lifetime / 20))`, without rounding, so a long token has a cutoff of 60 seconds and a short token a shorter one, never below 15 seconds. The SDK makes no refresh retry in the last cutoff seconds of a token's life.
For example, for a 1-hour token, whose cutoff is 60 seconds, if a refresh fails with 3 minutes left, the SDK makes a refresh retry with 90 seconds left. If that also fails, the next refresh retry would come with 45 seconds left. That is inside the cutoff, so the SDK makes no further refresh retry and uses the token until it expires. The SDK checks the cutoff again when a call is about to start a refresh retry. If no API call arrives until the token is inside the cutoff, the refresh retry is not made either.

## The settings in each SDK

| SDK | Setting | Where |
|---|---|---|
| JS | `tokenRefreshRatio?: number` | `credentials.config` |
| Go | `ClientCredentialsTokenRefreshRatio *float64` | `credentials.Config` |
| Python | `token_refresh_ratio: float \| None` | `CredentialConfiguration` |
| Java | `.tokenRefreshRatio(Double)` | `ClientCredentials` |
| .NET | `double? TokenRefreshRatio` | `CredentialsConfig` |
| Spring Boot starter | `openfga.credentials.config.token-refresh-ratio` | `OpenFgaProperties` |

- A `tokenRefreshRatio` that is not set uses the default, `0.8`.
- A value outside the accepted range makes client creation fail in all five SDKs, with the error that SDK already uses for an invalid configuration value. A ratio that is not a number (NaN) is also rejected. The ratio accepts any number in its range, with no limit on decimal places.

### Example in JS

The other SDKs take the same setting, under the name in the table above.

```javascript
const fgaClient = new OpenFgaClient({
  apiUrl: process.env.FGA_API_URL,
  credentials: {
    method: CredentialsMethod.ClientCredentials,
    config: {
      // apiTokenIssuer, apiAudience, clientId and clientSecret as today
      tokenRefreshRatio: 0.5, // optional, default 0.8
    },
  },
});
```

## Example 1: a 1-hour token and a 9-minute outage

This example uses a ratio of `0.8` and assumes a random jitter draw of `0` to keep the times simple, and that API calls arrive continuously. The token endpoint is down from 12:47:00 to 12:56:00.

| Time | What happens |
|---|---|
| 12:00:00 | Token A arrives with an `expires_in` of 3600 seconds. The buffer is 30 seconds, so the usable lifetime is 3570 seconds. `expiresAt` is 12:59:30 and `refreshAt` is 12:47:36. Until 12:47:36 every call uses token A and no token request is made. |
| 12:47:36 | The next call is sent at once with token A and succeeds. The background refresh fails. 11 minutes 54 seconds remain, so the refresh retry is at 12:53:33. |
| 12:53:33 | The endpoint is still down. The next call again uses token A and succeeds. The refresh fails. 5 minutes 57 seconds remain, so the refresh retry is at 12:56:31.5. |
| 12:56:31.5 | The endpoint is back. The next call uses token A, and the background refresh stores token B (`expiresAt` 13:56:01.5, `refreshAt` 13:44:07.5). |

No API call failed or waited. Today, JS, Python, Java and .NET start replacing a token 5 to 10 minutes before it expires. Their calls would have started failing between 12:50 (longest jitter) and 12:55 (no jitter) and kept failing until 12:56, which is 1 to 6 minutes of failed calls. Go would not have failed here, because its 10-second buffer starts at 12:59:50, after the endpoint was back.

## Runway by token lifetime

The table assumes the jitter range of `0.1`. The short end of each range is a draw close to `0.1`, and the long end is a draw of `0`. The buffer is 30 seconds. Each range is the time left before the SDK's expiry at the refresh point, when the first refresh starts. A failed first refresh gets a refresh retry at half the remaining time, unless that point falls inside the cutoff, which is the usable lifetime divided by 20, at least 15 and at most 60 seconds.

| Token lifetime | Ratio `0.8` (default) | Ratio `0.5` | Refresh retry after a failed first refresh, at the default ratio |
| --- | --- | --- | --- |
| 24 hours | about 2.4 to 4.8 hours | about 9.6 to 12 hours | Yes |
| 1 hour | 5 min 57 s to 11 min 54 s | 23 min 48 s to 29 min 45 s | Yes |
| 30 minutes | 2 min 57 s to 5 min 54 s | 11 min 48 s to 14 min 45 s | Yes |
| 15 minutes | 1 min 27 s to 2 min 54 s | 5 min 48 s to 7 min 15 s | Yes |
| 10 minutes | 57 s to 1 min 54 s | 3 min 48 s to 4 min 45 s | Yes |
| 5 minutes | 27 s to 54 s | 1 min 48 s to 2 min 15 s | Depends on the jitter |

With the defaults, a token of 180 seconds (3 minutes) or less gets one refresh, and a token of 330 seconds (5.5 minutes) or more has room for a refresh retry. Between the two it depends on the jitter. The jitter draw never reaches `0.1`. At exactly `0.1`, a token of 330 to 1,230 seconds would have its refresh retry due exactly on the cutoff, and none is made. These figures count from the moment the first refresh fails, so a refresh that takes long to fail leaves less room.

For a 5-minute token the SDK makes about one token request every 3 minutes 36 seconds to 4 minutes 3 seconds. Today JS, Python, Java and .NET make one on every API call. After a failed refresh, the cutoff of a 5-minute token is 15 seconds, so about 89 out of 100 tokens get a refresh retry, depending on the jitter. To give every 5-minute token a refresh retry, lower the ratio, for example to `0.7`. **_This will be noted explicitly in the README.md of each SDK._**

# How it Works
[how-it-works]: #how-it-works

## Token state

The SDK keeps seven values together. They are the access token, `receivedAt`, `refreshAt`, `expiresAt`, the age guard, the cutoff and whether the next refresh is a refresh retry. It replaces them as one atomic update, so a reader always gets values that belong to the same token.

When a token exchange returns a token with lifetime `T`, and its response arrives at `receivedAt`:

- `buffer = min(30 seconds, T / 2)` and `usableLifetime = T - buffer`.
- `expiresAt = receivedAt + usableLifetime`.
- `refreshAt = receivedAt + usableLifetime * effectiveRatio`, where `effectiveRatio = tokenRefreshRatio + jitter`. The `jitter` is drawn once per token from `[0, jitterRange)` (`0` included, `jitterRange` never reached), and `jitterRange = min(0.1, 0.9 - tokenRefreshRatio)`.
- `ageGuard = min(5 minutes, usableLifetime / 2)`.
- `cutoff = max(15 seconds, min(60 seconds, usableLifetime / 20))`, used only to decide whether a refresh retry is made.
- The lifetime comes only from `expires_in` in the token exchange response, and the SDK does not decode the access token or read its `exp` claim, even when the token is a JWT. OAuth treats an access token as opaque to the client ([RFC 6749, section 1.4](https://datatracker.ietf.org/doc/html/rfc6749#section-1.4)), and the JWT access-token profile says the client must not inspect it ([RFC 9068, section 6](https://datatracker.ietf.org/doc/html/rfc9068#section-6)). Reading `exp` was considered and rejected ([Unresolved question 5](#unresolved-questions)), and [Prior Art](#prior-art) has a survey.
- `receivedAt` is the time the response arrives, read on the SDK's own clock, so expiry does not depend on the issuer's clock. The buffer absorbs the delay before the response arrives, OpenFGA's clock running ahead of the issuer's, and a changed machine clock.
- `expires_in` is optional in [RFC 6749, section 5.1](https://datatracker.ietf.org/doc/html/rfc6749#section-5.1). A missing or zero `expires_in` is handled as each SDK handles it today, and one shared behaviour is tracked in [openfga/sdk-generator#755](https://github.com/openfga/sdk-generator/issues/755).
- The buffer is at most 30 seconds, as in gRPC-Go, which [subtracts 30 seconds from a token's expiry](https://github.com/grpc/grpc-go/blob/v1.85.0/credentials/jwt/token_file_call_creds.go#L177-L179) before it caches it. The buffer is also at most half the lifetime, so a short token keeps half its life. The age guard is longer, at most 5 minutes, because it has to be longer than the clock difference it tolerates. OpenFGA accepts a token only once its own clock has passed the token's `iat`, so a token issued `d` seconds ahead of OpenFGA's clock is accepted after `d` seconds, and if the age guard were shorter than `d` the SDK would replace every token before it became valid. [RFC 7519, section 4.1.4](https://datatracker.ietf.org/doc/html/rfc7519#section-4.1.4) calls a small leeway "usually no more than a few minutes", and [Microsoft.IdentityModel](https://github.com/AzureAD/azure-activedirectory-identitymodel-extensions-for-dotnet/blob/dev/src/Microsoft.IdentityModel.Tokens/TokenValidationParameters.cs) validates with 5 minutes of clock skew by default. The buffer stays at 30 seconds, because a token that OpenFGA considers expired early is handled by the [`401` handling](#handling-a-401), not by a longer buffer.

| `expires_in` | Buffer | Usable lifetime | Age guard |
|---|---|---|---|
| 86400 (24 hours) | 30 s | 86370 s | 5 min (300 s) |
| 300 (5 minutes) | 30 s | 270 s | 135 s |
| 60 | 30 s | 30 s | 15 s |
| 20 | 10 s | 10 s | 5 s |
| 5 | 2.5 s | 2.5 s | 1.25 s |

- All five SDKs read the time in UTC. If the machine's clock is set back, an expired token can look valid, and the [`401` handling](#handling-a-401) covers that ([Alternatives](#alternatives) explains why the SDKs do not use a monotonic clock). A negative age means the token is not kept.

## On each API call

Every API call finds the token in one of three cases.

| Case | When | What the call does |
|---|---|---|
| Case 1 (fresh) | `now < refreshAt` | Uses the token. |
| Case 2 (refresh due) | `refreshAt <= now < expiresAt` | Uses the token straight away. If no token exchange is running, it also starts one in the background, unless that would be a refresh retry inside the cutoff. The call does not wait for it. |
| Case 3 (no usable token) | First call, token discarded after a `401`, or `now >= expiresAt` | Waits for a token exchange, starting one if none is running. If the exchange fails, the call fails with the SDK's authentication error, as it does today. |

A streamed call takes its token when it starts and keeps it until the stream ends. A refresh during the stream does not affect it, and the next call uses the new token. A `401` that arrives before the stream starts is handled like any other `401` (see [Handling a 401](#handling-a-401)). The API executor (the SDK's raw request method) sends requests like any other API call.

The SDK does nothing between calls. It has no timer, so an idle client makes no token requests and has nothing to stop when the application exits. Creating a client still makes no network call.

## What the SDK does in each situation

A failure is a network error, a timeout, or an error response from the token endpoint after the SDK's usual request retries, and the SDK treats them all the same way. A Case 2 call never receives the error from an exchange it started or joined, because it does not wait on it. A Case 3 call waiting on the exchange does. With a token that is still valid, one can be waiting only if the clock was set back while the exchange ran.

| Situation | What the SDK does |
|---|---|
| A token exchange succeeds | In one atomic step, clears the record of the running exchange and stores the access token, `receivedAt`, `refreshAt`, `expiresAt`, the age guard and the cutoff together, with the refresh retry flag cleared. Calls that were waiting continue with the new token. |
| A background refresh fails, and half the remaining time leaves more than the cutoff | Clears the record of the running exchange, keeps using the current token and its `expiresAt`, and moves `refreshAt` to `now + (expiresAt - now) / 2`. No API call is affected. |
| A background refresh fails, and half the remaining time leaves the cutoff or less | Keeps using the current token until it expires. Sets `refreshAt` to `expiresAt`, so it makes no further refresh retry for that token. |
| A refresh retry has come due, and the first call after it arrives inside the cutoff | That call starts no exchange and uses the current token. Sets `refreshAt` to `expiresAt`, so no further refresh retry is made for that token. |
| The token exchange fails, and there is no usable token (Case 3, or the token expired while a background refresh was running) | Clears the record of the running exchange and leaves the token state as it is. Every call waiting on that exchange fails with the SDK's authentication error, as today. The next call starts a new exchange. |
| A `401` arrives, and the token was received within the age guard | Keeps the token and returns the `401` error. Nothing is resent and no token request is made. |
| A `401` arrives, and the token's age is at or above the age guard, or negative | Discards the token that was sent, waits for a new one and resends the request once. If the token exchange fails, the call returns the authentication error. If the resent request gets a `401` too, the SDK returns the `401` error, and keeps the new token while it is within its age guard. |
| A `401` arrives, but another call has already discarded or replaced that token | Discards nothing. The call gets a token again, either the newer token another call stored or the result of the shared exchange, and resends the request once. |
| A `403` or any other error | Keeps the token and handles the error as today. |
| A setting is outside its accepted values | Client creation fails with a validation error. |

## Pseudocode

The behaviour described as one language-neutral block.

```
// Client credentials only. Kept per client:
//   token     { accessToken, receivedAt, refreshAt, expiresAt, ageGuard, cutoff, isRetry }. Empty until the first
//             exchange, then always replaced as one atomic update.
//   exchange  the handle of the token exchange that is running, if any
//   lock      one per client. Every write to token or exchange is made under it.
//             A call that finds a fresh token takes no lock. Nobody holds it while waiting on the network.
//             Single-threaded runtimes need no lock.
// now: current UTC time, read at each use. handle: one token exchange, ending once with a token or an error.
// start f: begin f, return at once. f takes the lock when it ends, so it never runs inline while the caller
//   holds the lock. A worker may run it, or the caller on its own thread after releasing the lock.
// wait for h: pause until h ends, then get its token or error. on error: any early stop, even cancellation.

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
                // The refresh retry became due inside the cutoff before a call could start it. Start nothing;
                // later calls stay on the path without the lock until expiry.
                deferRefreshUntilExpiry(t)
            else:
                startOrJoinExchange()               // not waited for
            return t.accessToken
        e = startOrJoinExchange()                   // Case 3: no usable token

    // Outside the lock. A caller that cancels or times out stops only its own wait.
    return wait for e

// At most one exchange per client. Called with the lock held.
// Always returns the handle of the running exchange, or of the one it has just started.
startOrJoinExchange():
    current = exchange                              // the handle of the running exchange, if any
    if current is not empty:
        // Join it. The field is read under the lock, so it cannot be cleared before the return.
        // Later clearing is harmless as the caller holds the handle, which still ends with the token or error.
        return current
    e = new handle
    exchange = e                                    // recorded before the work starts
    start runExchange(e)
    // Return e, not the exchange field. The exchange can end before start returns.
    return e

// Started, not called: the caller does not wait for it. It takes the lock only after the token request ends,
// and clears the record in the same locked step that stores the token or backs off.
runExchange(e):
    try:
        // The existing token request and its request retries, unchanged. Each attempt has a timeout.
        response   = request a token
        receivedAt = now                            // the response has just arrived
        with lock:
            // Store first. If storing fails, the record still holds e, so no other exchange
            // can start before the error path retires e and backs off.
            storeNewToken(response, receivedAt)
            retire(e)
        end e with response.access_token
    on error:
        with lock:
            retire(e)
            backOff()
        // Case 3 calls waiting on e receive the error. A Case 2 call did not wait, so it never sees it.
        end e with the error

// Called with the lock held. Clears the record only if it still holds this handle.
// A safeguard: it can never clear the record of a newer exchange.
retire(e):
    if exchange is e:
        exchange = empty

// Called with the lock held.
storeNewToken(response, receivedAt):
    T              = response.expires_in            // missing or 0: each SDK's current behaviour
    buffer         = min(30 seconds, T / 2)
    usableLifetime = T - buffer
    // Sampled once per token. The jitter range is cut to what fits below 0.9.
    jitterRange    = min(0.1, 0.9 - tokenRefreshRatio)
    effectiveRatio = tokenRefreshRatio + random(0, jitterRange)
    token = { response.access_token,
              receivedAt,
              refreshAt: receivedAt + usableLifetime * effectiveRatio,
              expiresAt: receivedAt + usableLifetime,
              ageGuard:  min(5 minutes, usableLifetime / 2),
              cutoff:    max(15 seconds, min(60 seconds, usableLifetime / 20)),
              isRetry:   false }

// Whether a refresh retry at the given instant is inside the cutoff.
retryInsideCutoff(t, retryAt):
    return t.expiresAt - retryAt <= t.cutoff

// Called with the lock held when no further refresh retry will be made for t.
deferRefreshUntilExpiry(t):
    token = { t.accessToken,
              t.receivedAt,
              refreshAt: t.expiresAt,
              expiresAt: t.expiresAt,
              t.ageGuard,
              t.cutoff,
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
                  t.cutoff,
                  isRetry: true }

// Every API request.
sendToOpenFGA(request):
    accessToken = getAccessToken()
    response    = send(request, accessToken)        // existing request retries for 429 and 5xx unchanged
    if not tokenRejected(response):
        return response                             // not a 401

    // Rejected: a token within its age guard is kept and the 401 goes to the caller. Otherwise get a new
    // one (Case 3, or Case 1 if another call stored one). If the exchange fails, the call ends there.
    if not discardIfPastAgeGuard(accessToken):
        return response
    accessToken = getAccessToken()
    response    = send(request, accessToken)        // sent a second time, once
    if tokenRejected(response):
        discardIfPastAgeGuard(accessToken)          // the new token is normally still within its age guard
    return response                                 // a second rejection goes to the caller

// True for any 401. The body and the headers are not read.
tokenRejected(response):
    return response.status == 401

// Returns true when the request should be resent with another token.
discardIfPastAgeGuard(accessToken):
    with lock:
        t = token
        // Another call already discarded or replaced the token that was sent. Resend with any newer token.
        if t is empty or t.accessToken != accessToken:
            return true
        // Within the age guard: keep it. A negative age means the clock was set back, so it is not kept.
        age = now - t.receivedAt
        if 0 <= age < t.ageGuard:
            return false
        token = empty
        return true
```

## Concurrency rules

Every SDK follows the same five rules.

1. A call that finds a fresh token takes no lock. Every change to the token, or to the record of the running exchange, is made as one atomic step that replaces the token as a whole, so all the values of a token change together. A call that reads without the lock sees either the old token or the new one, never a mix. The SDK never holds a lock while it waits for a network call.
2. One token exchange runs at a time per client. Any number of concurrent calls send one token request. Calls in Case 2 return at once with the cached token and calls in Case 3 wait on the same exchange. The token is checked again before an exchange starts.
3. Every token request attempt has a timeout, and each SDK keeps its current request retries unchanged (retryable errors, retry count, back-off and `Retry-After`). There is no deadline for the whole exchange ([Unresolved question 4](#unresolved-questions)).
   The record of the running exchange is cleared in the same step that stores the new token or moves `refreshAt`. So a stuck endpoint cannot block later exchanges longer than its attempts take, and a call whose token was rejected after the age guard cannot rejoin the exchange that fetched that token.
4. One caller giving up (cancel or timeout) stops only its own wait. The exchange continues and the other calls get its result.
5. Background errors stay inside the SDK and never surface as unhandled errors in the application. A background refresh leaves no timer or non-daemon thread behind, so the application can shut down without closing the client.

## Handling a 401

A server may expire a token early ([draft 17 of OAuth 2.1, section 3.2.3](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-v2-1-17#section-3.2.3)). When a token is rejected as invalid, [RFC 6750, section 3.1](https://datatracker.ietf.org/doc/html/rfc6750#section-3.1) lets the client get a new access token and resend the request.

- This applies only to client credentials, and to every `401`. The SDK does not read the response body or the `WWW-Authenticate` header, because the signals differ between OpenFGA versions, gateways and the streamed path, and one rule is the same in all five SDKs.
- Some `401`s have nothing to do with the token. OpenFGA answers `401` with the code `forbidden` for a permission denial, where it should answer `403` ([openfga/openfga#3435](https://github.com/openfga/openfga/issues/3435)), and a gateway in front of OpenFGA can answer `401` for its own checks. The age guard bounds what such a `401` costs: one token request and one resend per age guard (see [Drawbacks](#drawbacks)).
- A `403` and any other error keep the token and are returned as today. A streamed call gets the same recovery when the `401` arrives before the stream starts ([Unresolved question 6](#unresolved-questions)).
- Token age is `now - receivedAt`. A token younger than the age guard (age at least 0, see [Token state](#token-state)) is kept and the `401` is returned, with no token request and no resend. A call that started in Case 3 has just fetched its token, so the token is normally still within its age guard.
- A token at or above the age guard, or with a negative age because the clock was set back, is discarded. The cached token is discarded only if it is still the token that was sent.
- The call is then in Case 3, or in Case 1 if another call has already stored a new token. It waits for the shared exchange, and if the exchange fails it returns the authentication error without resending.
- Otherwise the SDK resends the request once. If the resent request is rejected too, the SDK returns the `401` error, and the new token is normally kept within its age guard.
- The resend does not count against `maxRetry` (the SDK's request retries, see [Definitions](#definitions)) and happens even when `maxRetry` is `0`, so one API call sends at most `2 x (maxRetry + 1)` requests. Resending is safe for writes, because OpenFGA authenticates a request before it runs it.

A token can be rejected before the SDK considers it expired. OpenFGA's clock may be ahead of the issuer's, OpenFGA may no longer trust the key that signed the token, or a gateway in front of OpenFGA may reject it for its own reasons. A fresh token can also be rejected for a clock difference alone. OpenFGA checks `iat` with no leeway, so a token whose `iat` is slightly ahead of its clock is rejected and accepted a moment later. The age guard keeps a recently received token for up to 5 minutes, so such a rejection does not cause a fetch and resend on every call or extra requests to the token issuer. Servers and gateways handle clock skew differently, so the SDK does not rely on them. Revoking a token at the issuer does not by itself make OpenFGA reject it.

## Telemetry

Every successful token exchange, in the foreground or in the background, counts in the existing `fga-client.credentials.request` counter. All five SDKs get a new counter, `fga-client.credentials.request.failed`. One increment is one exchange that ends without a token, after all of its request retries, the same per-exchange meaning as the existing counter. A failed request that a request retry then completes adds nothing to it, and the existing counter keeps its meaning.

A failed background refresh is logged once per exchange where the SDK already has a way to log, as a warning with the error and the time left on the current token. A failed foreground exchange is not logged, because its caller gets the error.

## Where the changes land

1. `sdk-generator` gets the default values, the name of the failed token request counter as shared constants, and the README section for the new setting (`tokenRefreshRatio`, described under [The settings](#the-settings)).
2. The token logic is written by hand in each of the five SDK repositories, with one pull request per SDK. Each SDK is tested with the [Test scenarios](#test-scenarios) and a controlled clock. Implementation notes for each SDK live in its issue and pull request.
3. The Spring Boot starter gets the matching property `token-refresh-ratio` once the Java SDK release is out.
4. The CLI and the Terraform provider pick up the new behaviour with the default settings when they update `go-sdk`.

## Test scenarios

Every SDK covers these with a clock and a source of randomness that the test controls, so that refresh times can be checked exactly. The jitter is not a setting, so tests replace the random number with a fixed value. That replacement is internal to the SDK and is not something applications can use.

<details>
<summary>Cross-SDK test scenarios</summary>

1. Before the refresh point, calls use the cached token and make no token request. At the refresh point, the call returns at once with the current token and one background exchange starts. Later calls use the new token.
2. The refresh point is sampled once per token and lies in `[ratio, ratio + jitterRange)` of the usable lifetime.
3. The buffer is `min(30, expires_in / 2)` seconds. A token with `expires_in` of 3600, 60 and 20 gets a buffer of 30, 30 and 10 seconds, a usable lifetime of 3570, 30 and 10 seconds, and an age guard of 300, 15 and 5 seconds.
4. Expiry is measured from when the SDK received the token response, not from when it sent the request. With a token request that takes 5 seconds and `expires_in` of 3600, `expiresAt` is 3570 seconds after the response arrived.
5. A background refresh fails while the token is valid. No call fails, and the next refresh retry is at half the remaining time. After a failed refresh, no refresh retry starts inside the cutoff, even if it fell due outside it and the first call after it arrives inside it, and calls keep using the token until it expires. A first refresh that a call reaches only inside the cutoff still starts.
6. With no token or an expired one, the call waits. If the exchange fails, the call gets the authentication error and the next call starts a new exchange.
7. A background refresh is still running when the token expires. Calls made after expiry wait for that exchange and start no other, and use the new token if it succeeds or get the authentication error if it fails.
8. Many concurrent calls make one token request, both at the refresh point and with no token. With no token they share its result or its error.
9. One waiting call is cancelled. The others still get the token.
10. A token request attempt that never answers times out. The exchange ends and its record is cleared only after its last attempt, and until then Case 3 calls join it and Case 2 calls use the current token.
11. Request retries of a token request are unchanged in each SDK, in the foreground and in the background: the same errors are retried, the same number of times, with the same back-off, and `Retry-After` is handled as today.
12. A token exchange that fails before `start` returns still clears its record, and its handle ends with the error. A Case 3 call that started it gets the error, and the next call can start a new exchange at once. A Case 2 call that started it returns the current token, and the next refresh retry follows the usual back-off, at half the remaining time, or none inside the cutoff.
13. On a `401` for a token at or above the age guard, the token is discarded, a new one is fetched and the request is resent once. The body and headers make no difference, so the test covers a `401` with the code `invalid_claims`, one with the code `forbidden`, one with no body, and one with a `WWW-Authenticate` header with `invalid_token`. If the resent request gets a `401` too, that second `401` goes to the caller, the new token is kept while it is within its age guard, and nothing is sent a third time.
14. On a `401` for a token within the age guard, the token is kept and the `401` is returned, with no token request and no resend. This covers a call that started in Case 3. A `401` for a token whose age is exactly the age guard discards the token and resends once, and a token with `expires_in` of 60 is kept on such a `401` while it is under 15 seconds old.
15. A token that OpenFGA rejects only because its `iat` is ahead of OpenFGA's clock is kept on the `401` while it is within its age guard, and once OpenFGA's clock passes the `iat` a later call uses the same token and succeeds with no extra token request. With an `expires_in` of 3600, a token whose `iat` is 4 minutes ahead is kept and succeeds once OpenFGA's clock passes it, and a token whose `iat` is 6 minutes ahead is discarded and replaced at an age of 5 minutes. A rejection at or above the age guard discards it, as in test 13.
16. Parallel rejections of one token cause one exchange and do not discard a newer token. A call whose token is rejected after its age guard does not rejoin the completed exchange that fetched that token, because that exchange cleared its record in the same step that stored the token. The call may use a newer valid token that another call has stored since, without a new exchange.
17. A `403` keeps the token, whatever its body says. No token request is made and nothing is resent.
18. A ratio below `0.5` or above `0.9` and a ratio that is not a number are rejected. A ratio of `0.5` and of `0.9` are accepted. An invalid value fails when the client is created, with the error that SDK uses for an invalid configuration value.
19. A `tokenRefreshRatio` that is left out uses its default of `0.8`.
20. A ratio above `0.8` is accepted, and the refresh point never passes `0.9` of the usable lifetime, because the jitter range is cut to `0.9` minus the ratio. A ratio of `0.9` gets no jitter.
21. A failed background refresh raises nothing in the application, and the process can exit without closing the client.
22. A token exchange that ends without a token, in the foreground or in the background, adds one to `fga-client.credentials.request.failed`, however many attempts it made, and nothing to `fga-client.credentials.request`. An exchange whose first attempt fails and whose request retry succeeds adds one to `fga-client.credentials.request` only.
23. The resend after a rejected token still happens when `maxRetry` is `0`, and it does not use up the request retries of either send.
24. At the refresh point, the issuer returns the access token the SDK already holds, with an `expires_in` equal to the time that token has left. The SDK stores it as a new token, with `receivedAt`, `refreshAt`, `expiresAt`, the age guard and the cutoff taken from that response, and calls keep sending it without waiting. No call fails because of the refresh.
25. A token response without `expires_in`, or with `0`, is handled as that SDK handles it today.
26. Short tokens keep fractional durations. A token with `expires_in` of 5, received at 10.4 seconds on the test clock, gets a buffer of 2.5 seconds, a usable lifetime of 2.5 seconds, `expiresAt` at 12.9 seconds and an age guard of 1.25 seconds. With a ratio of `0.8` and a random jitter draw of `0`, `refreshAt` is at 12.4 seconds. None of these is rounded. A rejection at an age of 1.24 seconds keeps the token, and one at 1.25 seconds discards it.
27. A token response that the SDK cannot store, for example one whose `expires_in` is too large for the runtime's date type, fails the exchange like any other failure. The record of the exchange is cleared only in the step that backs off, so until then a Case 2 call starts no second exchange. The current token keeps its `expiresAt` and gets the usual back-off. SDKs where storing cannot fail skip this test.
28. A streamed call in Case 1, 2 and 3 gets its token like a non-streamed call. A Case 2 refresh does not delay the stream.
29. A background refresh starts or finishes while a long stream is open. The stream keeps the token it started with, and the next call uses the new token.
30. A streamed `401` whose body carries code `16` follows the same rules as any other `401` ([Unresolved question 6](#unresolved-questions)). For a token at or above its age guard, the token is discarded, a new one is fetched and the stream request is resent once. For a token within its age guard, the token is kept and the `401` is returned.
31. A request through the API executor (the SDK's raw request method) without streaming follows Cases 1 to 3. A `401` is resent once, and the resend does not count against `maxRetry`.
32. A request through the API executor with streaming follows the same `401` recovery as other streamed calls (see test 30).
33. The test clock is set back to before a token's `receivedAt`. A `401` discards it, a new token is fetched and the request is resent once, as in test 13.
34. The cutoff comes from the token's usable lifetime, as `max(15, min(60, usable lifetime / 20))` seconds, with no rounding. A usable lifetime of 100, 270, 777 and 1200 or more gives a cutoff of 15, 15, 38.85 and 60 seconds.
35. At the default ratio of `0.8`, for every jitter draw in `[0, 0.1)`, including one just under `0.1`, a token with `expires_in` of 330 gets a refresh retry after a failed first refresh, and one with `expires_in` of 180 never does. A refresh retry that is due with exactly the cutoff left before expiry is not made, and one that is due with a little more than the cutoff left is.

</details>

# Migration
[migration]: #migration

The refresh itself is not a breaking change. It removes the old buffer constants (see [The old buffer constants](#the-old-buffer-constants)) and changes no other public API. The `tokenRefreshRatio` setting is optional, and so is the matching property in the Spring Boot starter.

## What changes without any code change

- Tokens are requested, with the default ratio, at 80 to 90% of the usable lifetime (the lifetime minus a buffer of up to 30 seconds) instead of 5 to 10 minutes before expiry (10 seconds in Go). For a 24-hour token that is about 35 requests a month per always-on instance instead of about 30. For a token of 5 minutes or less, JS, Python, Java and .NET make one request per 80 to 90% of a usable lifetime instead of one per API call.
- A failed token exchange no longer fails an API call while the current token is valid.
- A `401` is resent once with a new token, unless the token was received within the age guard.
- JS and Go token requests get a timeout of 10 seconds per attempt when none is configured. Today they have none.
- Token requests send the SDK's User-Agent and no longer send the default headers set for API calls (like baseOptions.headers in JS). Those headers can hold a credential meant for a gateway in front of OpenFGA, so they no longer go to the token issuer. An application that relied on one of them reaching the issuer, for example because a gateway in front of the issuer requires it, would need to send it another way.

## The old buffer constants

The SDKs no longer use `TokenExpiryThresholdBufferInSec` and `TokenExpiryJitterInSec` (`TOKEN_EXPIRY_THRESHOLD_BUFFER_IN_SEC` and `TOKEN_EXPIRY_JITTER_IN_SEC` in Python and Java). They were never configurable, so no setting is removed. Code that references them stops compiling or importing. The SDKs are pre-1.0, so the constants are removed in the release that ships this change, as a minor version (see [Unresolved question 1](#unresolved-questions)).

# Drawbacks
[drawbacks]: #drawbacks

- Long-lived tokens are requested more often. For a 24-hour token, an instance that runs all month makes about 35 token requests at the default ratio and about 55 at `0.5`, against about 30 today. This matters where the issuer meters or rate limits token requests, and short-lived tokens go the other way.
- Failed refreshes of short-lived tokens get few refresh retries. At the default ratio, a token of 180 seconds (3 minutes) or less gets one background refresh, and if it fails the token is used until it expires and the next call waits. A token between 180 and 330 seconds gets a refresh retry only for some draws of the jitter, and one of 330 seconds or more always gets one. For a long token the refresh retry comes at half the remaining time (1.2 to 2.4 hours later for a 24-hour token at the default ratio) while the current token stays valid.
- A failed background refresh normally fails no API call, so a wrong secret or an unreachable issuer can go unnoticed until the token expires, unless the application watches `fga-client.credentials.request.failed` or the log where the SDK has one. A Case 2 call never receives the error.
- A token used until it expires can still be rejected in its last moments. If the response delay, OpenFGA's clock running ahead of the issuer's and any setting back of the machine's clock together exceed the buffer, a call sent just before the SDK's expiry can get `401`, because OpenFGA allows no leeway on expiry. The SDK then handles it as a rejected token (see [Handling a 401](#handling-a-401)). This happens only when the token was not replaced before it expired, because a refresh failed or because no call arrived after the refresh point. Today the SDKs treat a token as expired 10 seconds early in Go and at least 5 minutes early in the others.
- A recently received token that OpenFGA rejects is kept for up to the age guard (5 minutes at most, less for short tokens), so calls can fail during that window. This also applies right after a Case 2 refresh, when the previous token may still have hours left. Today's SDKs have the same exposure at every refresh. A persistent rejection, for example a wrong audience, costs about one extra token request and one resend per age guard. For a client that calls every second and an age guard of 5 minutes, which is every token of 630 seconds or more, that is at most 288 a day. A shorter token has a shorter age guard. It is 135 seconds for a 300 second token (at most 640 a day) and 15 seconds for a 60 second token (at most 5,760 a day). After a key change at OpenFGA, a token received just before it keeps being rejected until it reaches the age guard, where today it is rejected until it expires. A `401` that has nothing to do with the token, for example a permission denial that OpenFGA answers with `401` ([openfga/openfga#3435](https://github.com/openfga/openfga/issues/3435)) or one from a gateway in front of OpenFGA, is treated the same way, so it too costs at most one token request and one resend per age guard.
- Two valid tokens exist for longer. No token lives longer than before, but the old token is not cancelled when a new one is fetched. For a 24-hour token both are accepted for at most 10 minutes today and for about 2.4 to 4.8 hours with the default ratio, which matters if the unused token leaked.
- An idle client does not refresh, so if no call arrives between the refresh point and expiry the next call waits for a token exchange, as a first call does. An issuer that returns the same token again gives no runway, the SDK stores it as a new token, refreshes come closer together and no call fails because of the refresh. If the endpoint keeps returning the same token, it is replaced only when it expires, so the next call waits.

# Alternatives
[alternatives]: #alternatives

- A configurable buffer in seconds would keep the refresh a fixed time before expiry. One default cannot suit both a 5-minute and a 24-hour token, so many deployments would have to tune it, and a failed token exchange would still fail the API call.
- A timer in each client would refresh on a schedule whether or not the client is in use. Idle clients would keep requesting tokens they never use, and applications that never close the client would leak the timer.
- Retrying a failed refresh every few seconds is what Envoy (every 2 seconds) and Kafka (every 10) do. It notices a recovery sooner but keeps sending requests to an endpoint that is already failing, while halving the remaining time sends few requests during an outage at the cost of a slower first refresh retry (see [Drawbacks](#drawbacks)).
- A default ratio of `0.5` gives more runway (see [Runway by token lifetime](#runway-by-token-lifetime)) but about 55 token requests a month for a 24-hour token instead of about 35, so `0.8` is the default and `0.5` stays available as a setting.
- Reading the expiry from the token's `exp` claim would remove the small difference between the SDK's expiry and the issuer's. The SDKs use only `expires_in` (see [Unresolved question 5](#unresolved-questions)).
- Taking the expiry from the time the token request is sent, not from the time the response arrives, would keep a slow response from pushing the SDK's expiry past the issuer's. It would not cover OpenFGA's clock running ahead of the issuer's, or the SDK's clock being changed while the token is in use, and OpenFGA allows no leeway on expiry, so a margin would still be needed. A buffer taken from the receive time covers the response time as well, up to its size, so one rule handles all three.
- Using a token until the full `expires_in` has passed, with no buffer, would let a slow token response push the SDK's expiry past the issuer's, because `expires_in` describes the token's remaining life when the issuer sent it. If such a token was not replaced in time, a call sent in that gap could get a `401`. The buffer keeps the SDK's expiry earlier than the issuer's.
- A monotonic clock, which only counts elapsed time, would ignore corrections to the machine's clock but can stop while the machine sleeps, so an expired token could look valid afterwards. [`golang.org/x/oauth2`](https://github.com/golang/oauth2/commit/00dc70155e4c968f5afa403a799926838a4aa28f) compares on the wall clock for that reason. Only some SDKs could use it, so they would differ, and with UTC only Python and .NET change.
- Resending only after a `401` that says the token was rejected, by reading an OpenFGA error code in the body or a `WWW-Authenticate` header with `invalid_token`, would not spend a token request on a `401` that is not about the token. It needs each SDK to parse the body, the codes differ between OpenFGA versions (`invalid_claims` from v1.8.1, `auth_failed_invalid_*` before), `invalid_claims` also covers a wrong audience or issuer that a new token will not fix, a gateway `401` may carry neither signal, and the streamed path wraps its body in a different shape with a code (`16`) shared by several errors ([openfga/openfga#3435](https://github.com/openfga/openfga/issues/3435)). Treating every `401` as a rejected token is done by some libraries, for example [google-auth for Python](https://github.com/googleapis/google-auth-library-python/blob/v2.48.0/google/auth/transport/__init__.py#L41-L46), and the age guard limits its cost.
- Putting the setting on the client, or accepting it per request, was also considered. It applies only to client credentials, so it sits on that configuration object, and a token is shared by every request made with the same credentials, so a per-request value would have no clear meaning.
- Doing nothing means a token endpoint outage keeps failing API calls while a valid token sits unused, and JS, Python, Java and .NET keep requesting a new token on every call when tokens live 5 minutes or less.
- Doubling the age guard after each rejected exchange was suggested in review. The guard starts at 30 seconds, doubles after each rejection up to a cap of 10 minutes, and resets after the first accepted request. That limits a rejection that never clears, for example a wrong audience, to about 148 token requests a day for a client that calls every second and a long-lived token. The first rejection after a real key change at OpenFGA still recovers within 30 seconds. The cost is state that spans tokens. A fixed age guard of 5 minutes needs no such state and limits the same case to 288 token requests a day for a token of 630 seconds or more (see [Drawbacks](#drawbacks) for shorter tokens), but a token received just before a real key change can then be rejected for up to 5 minutes instead of 30 seconds.
- Asking OpenFGA to accept a small clock skew would remove most early rejections, but leeway on `exp` lets an expired token through, and the SDKs still talk to OpenFGA versions and gateways that have no leeway, so the age guard stays. Changing OpenFGA is a separate decision outside this RFC.

# Prior Art
[prior-art]: #prior-art

<details>
<summary>Prior art and how other OAuth clients take token expiry</summary>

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

The second group uses a fixed buffer before expiry: [`golang.org/x/oauth2`](https://github.com/golang/oauth2/blob/master/token.go) (10 seconds; the Go SDK's token code is derived from it), [Spring Security](https://github.com/spring-projects/spring-security/blob/main/oauth2/oauth2-client/src/main/java/org/springframework/security/oauth2/client/ClientCredentialsOAuth2AuthorizedClientProvider.java) (1 minute), the [OpenTelemetry Collector](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/v0.165.1/extension/oauth2clientauthextension/factory.go#L26-L30) `oauth2client` extension (5 minutes) and [gRPC-Go](https://github.com/grpc/grpc-go/blob/v1.85.0/credentials/jwt/token_file_call_creds.go#L76-L118) JWT file credentials.
The gRPC-Go credentials read a JWT from a file and take its expiry from `exp`, with no token exchange. They refresh in the background from 1 minute before a cached expiry that is 30 seconds before `exp`, and keep the cached token until that cached expiry if a refresh fails. The OpenFGA SDKs are in this group today.

This proposal follows the first group. Its default ratio matches Kubernetes, Kafka and Flux, and like Envoy, SPIRE, Kubernetes and Kafka it keeps the current token after a failed refresh. Those projects retry within seconds or minutes, while this proposal waits half the remaining time. Linkerd is the one example of a proportional wait.

Some of these projects also stop using a token a fixed margin before it expires. gRPC-Go subtracts [30 seconds for clock skew and server processing time](https://github.com/grpc/grpc-go/blob/v1.85.0/credentials/jwt/token_file_call_creds.go#L177-L179), and Kafka keeps a [refresh buffer of 5 minutes by default](https://github.com/apache/kafka/blob/4.4.0/clients/src/main/java/org/apache/kafka/common/config/SaslConfigs.java#L104-L110) (`sasl.login.refresh.buffer.seconds`). This proposal's buffer follows gRPC-Go's 30 seconds, and is cut to half the lifetime for a token shorter than a minute.

## How other OAuth clients take token expiry

Background for [Unresolved question 5](#unresolved-questions). The first six rows take the expiry from `expires_in` and do not decode the access token. keycloak-js, gRPC-Go and the Kubernetes client decode a JWT for its expiry, and SpiceDB has no token exchange.

| Project | Where the expiry comes from | Without `expires_in` |
|---|---|---|
| [golang.org/x/oauth2](https://github.com/golang/oauth2/blob/0f01e8215572819016fac21b005f5f32ba407798/internal/token.go#L79-L84) | Current time plus `expires_in`, for JSON and [form-encoded](https://github.com/golang/oauth2/blob/0f01e8215572819016fac21b005f5f32ba407798/internal/token.go#L297-L301) responses | Expiry stays unset, the token is [never treated as expired](https://github.com/golang/oauth2/blob/0f01e8215572819016fac21b005f5f32ba407798/token.go#L138-L148) |
| [Spring Security](https://github.com/spring-projects/spring-security/blob/79f5b605418f331839c63ade125f2e4ba15209fb/oauth2/oauth2-core/src/main/java/org/springframework/security/oauth2/core/endpoint/OAuth2AccessTokenResponse.java#L223-L232) | Time the response is processed plus `expires_in` | [Read as `0`](https://github.com/spring-projects/spring-security/blob/79f5b605418f331839c63ade125f2e4ba15209fb/oauth2/oauth2-core/src/main/java/org/springframework/security/oauth2/core/endpoint/DefaultMapOAuth2AccessTokenResponseConverter.java#L86-L88), so with the [default clock skew of 60 seconds](https://github.com/spring-projects/spring-security/blob/79f5b605418f331839c63ade125f2e4ba15209fb/oauth2/oauth2-client/src/main/java/org/springframework/security/oauth2/client/ClientCredentialsOAuth2AuthorizedClientProvider.java#L48) in the [expiry check](https://github.com/spring-projects/spring-security/blob/79f5b605418f331839c63ade125f2e4ba15209fb/oauth2/oauth2-client/src/main/java/org/springframework/security/oauth2/client/ClientCredentialsOAuth2AuthorizedClientProvider.java#L100-L103) the next call fetches a new token |
| [Authlib](https://github.com/authlib/authlib/blob/804c9ccd1657c2e95c913acd1bf352595d5d905d/authlib/oauth2/rfc6749/wrappers.py#L1-L29) | Current time plus `expires_in`, or a server-sent `expires_at` | `is_expired` gives no answer and [`ensure_active_token`](https://github.com/authlib/authlib/blob/804c9ccd1657c2e95c913acd1bf352595d5d905d/authlib/oauth2/client.py#L388-L392) treats the token as active |
| [oauthlib](https://github.com/oauthlib/oauthlib/blob/179287a5f9067aac7b1c0d71c4c5e083ccbf58f2/oauthlib/oauth2/rfc6749/parameters.py#L474-L527) | Current time plus `expires_in`, or a server-sent `expires_at` | [`add_token`](https://github.com/oauthlib/oauthlib/blob/179287a5f9067aac7b1c0d71c4c5e083ccbf58f2/oauthlib/oauth2/rfc6749/clients/base.py#L215-L216) does not check expiry |
| [openid-client](https://github.com/panva/openid-client/blob/7b4cefd10a175d2d44eadfc65f96967875941af8/src/index.ts#L2188-L2224) | `expiresIn()` helper, from the time the response was processed plus `expires_in`; it does not cache tokens or decide when to refresh | Returns `undefined` |
| [oauth4webapi](https://github.com/panva/oauth4webapi/blob/71dcfe26a3d361bb958fd5909dbf88747b605f38/src/index.ts#L3823-L3829) | Parses and checks `expires_in`, the application handles expiry | Left to the application |
| [keycloak-js](https://github.com/keycloak/keycloak-js/blob/be42d6adf8477153e9170dcdb98ec198f2c27a54/lib/keycloak.js#L1872-L1873) | Decodes the access token. It estimates the difference between the browser's clock and the server's from the token's `iat` and the local time halfway through the token request ([lines 1591-1599](https://github.com/keycloak/keycloak-js/blob/be42d6adf8477153e9170dcdb98ec198f2c27a54/lib/keycloak.js#L1591-L1599) and [1880-1881](https://github.com/keycloak/keycloak-js/blob/be42d6adf8477153e9170dcdb98ec198f2c27a54/lib/keycloak.js#L1880-L1881)), and judges expiry from `exp` corrected by that difference ([`isTokenExpired`](https://github.com/keycloak/keycloak-js/blob/be42d6adf8477153e9170dcdb98ec198f2c27a54/lib/keycloak.js#L1531-L1552)) | Does not use `expires_in` for this. It is the adapter for tokens from the Keycloak server |
| [gRPC-Go](https://github.com/grpc/grpc-go/blob/v1.85.0/credentials/jwt/file_reader.go#L91-L117) JWT file credentials | Decodes `exp` of a JWT read from a file | No token response and no `expires_in`, not an OAuth token exchange |
| [Kubernetes client](https://github.com/kubernetes/client-go/blob/96596e7a999d6a7b10f037ee1eabe384c4dd91a2/plugin/pkg/client/auth/oidc/oidc.go#L332-L351) | Decodes `exp` from the ID token, which it [sends as its bearer token](https://github.com/kubernetes/client-go/blob/96596e7a999d6a7b10f037ee1eabe384c4dd91a2/plugin/pkg/client/auth/oidc/oidc.go#L196-L226), not from an access token. OpenID Connect requires the client to validate the ID token, including `exp` ([OpenID Connect Core, section 3.1.3.7](https://openid.net/specs/openid-connect-core-1_0.html#IDTokenValidation)), because the ID token is addressed to the client | A client credentials exchange returns no ID token, so this does not apply to the SDKs |
| [SpiceDB client](https://github.com/authzed/grpcutil/blob/9968d92209a5ad66cb24b0f42f0cdb4f2f930ee7/dial_opts.go#L133-L141) | Sends a fixed key it is given | No token exchange |

Authlib and oauth4webapi also contain code for an API to validate the JWT access tokens it receives ([Authlib](https://github.com/authlib/authlib/blob/804c9ccd1657c2e95c913acd1bf352595d5d905d/authlib/oauth2/rfc9068/token_validator.py), [oauth4webapi](https://github.com/panva/oauth4webapi/blob/71dcfe26a3d361bb958fd5909dbf88747b605f38/src/index.ts#L6486-L6491)). That is the receiving server reading the token, not the client reading its own.

</details>

# Unresolved Questions
[unresolved-questions]: #unresolved-questions

1. Should the old buffer constants be removed in the same release? These are the constants named under [Migration](#migration). No SDK lets an application change them, so removing them changes no behaviour, but code that reads them by name stops compiling or importing.
   - Alternative: deprecate them in that release and remove them in a later one.

   **Resolved.** The SDKs remove the old buffer constants in the release that ships this change, with no deprecation cycle. No SDK lets an application change them and nothing uses them once this change lands, so removing them changes no behaviour (see [Migration](#the-old-buffer-constants)).
2. How should a failed background refresh be reported? No SDK has a counter for failed token requests today, because a failed token request has always failed an API call. Logging differs between the SDKs. Python uses the standard `logging` module. Go and Java print only in a debug mode. JS prints a console warning in one place, and .NET prints nothing.

   **Resolved.** A failed token exchange is counted in a new counter, `fga-client.credentials.request.failed`, in all five SDKs. One increment is one exchange that ends without a token, after all of its retries, which is the same per-exchange meaning as `fga-client.credentials.request` (see [Telemetry](#telemetry)). A warning is logged only where the SDK already has a logger: the `logging` module in Python and `console.warn` in JS. Go, Java and .NET get the counter only.
3. Should a call that starts in Case 3 use the `401` path? The `401` path exists for a cached token that was revoked, or that expired on the server before the SDK expected. A call in Case 3 has just fetched its token. If OpenFGA rejects that token, the proposal still discards it, fetches another and resends the request, although one more new token is unlikely to be accepted either. The alternative is to return the `401` straight away when the rejected token was fetched by the same call. A call that keeps getting `401` would then make one token request and send one request to OpenFGA, instead of two of each.

   **Resolved.** A call that starts in Case 3 has just fetched its token, so the token is normally still within its age guard when the `401` arrives, and the SDK returns the `401` without another token request or a resend (see [Handling a 401](#handling-a-401)). Only a request that takes longer than the age guard discards the token and is resent once, as for any other call.
4. Should a token exchange have an overall deadline? Each attempt has a timeout, but an exchange also includes the SDK's retries and the waits between them, which follow `Retry-After` where the SDK honours it. A slow issuer can therefore hold Case 3 calls for a long time. This RFC sets no overall deadline until this is decided.
   - For: it bounds how long a Case 3 call can wait on one exchange, whatever the SDK's retry settings are.
   - Against: an exchange that ends before the issuer's `Retry-After` has passed lets the next call start a new one sooner than the issuer asked, which adds load to a struggling issuer.

   **Resolved.** No overall deadline. Each attempt has a timeout and request retries are finite, so an exchange always ends, and a waiting call can stop earlier on its own timeout or cancellation (see rule 4 of the [Concurrency rules](#concurrency-rules)).
5. Should the SDK decode the access token and take its expiry from `exp`? This RFC takes the expiry from `expires_in` only.
   Only the `oidc` authentication mode uses tokens from a token exchange ([run.go](https://github.com/openfga/openfga/blob/a6d23adba6a686d94d337958816559acb191f4c1/cmd/run/run.go#L558-L569)), and it requires a JWT with `exp` ([oidc.go](https://github.com/openfga/openfga/blob/a6d23adba6a686d94d337958816559acb191f4c1/internal/authn/oidc/oidc.go#L98-L134)). The survey of other libraries is in [Prior Art](#prior-art).
   - For: `exp` is the expiry OpenFGA checks, and it does not move when the token response is slow to arrive.
   - Against: [RFC 9068, section 6](https://datatracker.ietf.org/doc/html/rfc9068#section-6) says the client MUST NOT inspect the access token, and `exp` is on the issuer's clock, so a clock difference would move the SDK's expiry.
   - Against: both paths would be needed, because a token behind a gateway may not be a JWT. The ratio and jitter, the buffer, `401` handling, the shared exchange and back-off are still needed either way.

   **Resolved.** The SDK takes the expiry from `expires_in` only. It does not decode the access token and does not read `exp`, even when the token is a JWT that carries it (see [Token state](#token-state)).
6. Should streamed calls use `401` recovery? On OpenFGA's streamed path an authentication failure returns HTTP `401` before any results, but the body is wrapped as `{"error":{"code":16,"message":"invalid claims","details":[]}}`, with no top-level error code and no Bearer challenge. Code `16` is shared by `invalid_claims`, `unauthenticated`, `bearer_token_missing` and `forbidden` ([openfga/openfga#3435](https://github.com/openfga/openfga/issues/3435)).
   - For matching the nested message: it lets a streamed request with an invalid token recover. Against: message text is not a stable API signal and SDKs would need new code to read it.
   - For excluding streamed calls: it avoids message text and avoids retrying non-token failures that share code `16`. Against: a streamed call that gets this `401` keeps the token and returns the error until refresh or another call replaces it.

   **Resolved.** Streamed calls are not excluded from `401` recovery. They use the same recovery as other calls, because it reads only the status code and not the body (see [Handling a 401](#handling-a-401)), so code `16` and the nested message do not matter. OpenFGA answers a streamed authentication failure with `401` before it sends any result, so the SDK sees the status before it reads the stream. A token at or above its age guard is discarded, a new one is fetched and the request is resent once, and a token within its age guard is kept and the `401` is returned. A stream that has started is never resent. 401 handling applies only to the authentication step before the stream starts, and the SDK does no 401 handling once results are streaming.
