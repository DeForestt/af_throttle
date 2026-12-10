# af_throttle

An in-memory, exact sliding-window limiter for AFlat, plus a helper for `HTTP/Server` middleware. Each `SlidingWindow` is one policy: it permits at most `limit` accepted requests per key during the preceding `duration_ms` milliseconds. Denied requests do not extend the window. A timestamp expires exactly at the window boundary.

```aflat
import SlidingWindow from "af_throttle/mod";
import uni_string from "uni_string";

let limiter = new SlidingWindow(100, #60000, 10000);
let key = new uni_string("publish:user-123");
let decision = limiter.check(key);
if !decision.allowed {
    // decision.retry_ms is the remaining wait, rounded in milliseconds.
};
```

Use the import path assigned when installing the package. `check` reads the monotonic clock. `checkAt(key, now_ms)` accepts an injected monotonic time for tests; times passed to a limiter must be nonnegative. Times earlier than the last check are clamped to preserve timestamp order. A failed clock read returns a denied decision with `retry_ms == 0`.

`max_keys` bounds the number of tracked keys. When full, the limiter removes expired entries before admitting a new key, preserving all active windows. If all slots are still active, the new key is denied with `retry_ms == 0` (capacity unavailable). Each queue holds at most `limit` timestamps. The scan and copy at capacity runs under the limiter lock; choose limits with memory and latency in mind. Positive limits, duration and key capacity are required.

## HTTP server integration

Register the middleware on your server and opt individual endpoints in with `rate.ENABLE()`, as you would with a `flat_log` metadata tag. Configure it once before starting the server:

```aflat
import unordered_map from "Collections/unordered_map";
import {configure, hooks, ENABLE} from "af_throttle/http" under rate;

rate.configure(100, #60000, 10000);

// On the server class:
fn rateLimit() -> unordered_map::<adr, adr> : Middleware {
    return rate.hooks();
};

// Add rate.ENABLE() to the endpoint's metadata list:
// : GET("/api/packages", [rate.ENABLE()])
```

Use the import path assigned when installing the package. The middleware does nothing for endpoints without its tag. All tagged endpoints share the configured per-key quota.

By default the key is the first nonempty header found in this order: `X-API-Key`, `API-Key`, `X-API-Token`, and `Authorization`. Header names are case-insensitive. The header value is hashed before it is stored. Missing or empty values produce a 401. These headers are supplied by clients: unless your authentication layer validates them, clients can choose new values to obtain new quotas. This default does not authenticate requests or provide IP-based abuse protection. Register authentication before the limiter when the quota should apply to authenticated credentials.

You can supply a fourth argument to `configure` to select a different identity. The callback takes `(Server, HTTPMessage, vector::<uni_string>)` and returns `option::<uni_string>`; `None` or an empty key produces a 401. For example, after the registry's authentication middleware stamps `auth.keyId` into request metadata:

```aflat
import Server from "HTTP/Server";
import HTTPMessage from "HTTP";
import uni_string from "uni_string";
import vector from "Collections/Vector";
import option from "Utils/option";

fn rateKey(const Server server, const HTTPMessage message,
           const vector::<uni_string> metadata) -> option::<uni_string> {
    const let key = new uni_string("auth.keyId");
    return message.metadata.get(key);
};

rate.configure(100, #60000, 10000, rateKey);
```

Allowed requests continue to the endpoint. Quota rejections return HTTP 429 with `Retry-After` rounded up to seconds. A failed clock read, an unconfigured adapter, or exhausted key capacity returns HTTP 503. Arrange logging before the limiter if rejected requests should be logged. The server only runs middleware for matched endpoints, after parsing the request. The middleware supports both `listen()` and `listenAsync()` and requires an AFlat `HTTP/Server` version supporting `beforeMetaResult`; older versions silently ignore the hook.

The server stores function pointers without captured state, so the adapter currently supports one process-wide configuration. All servers using these hooks in that process share its limiter. Do not reconfigure it while serving requests.

State is process-local and resets on restart. Multiple processes or hosts enforce separate quotas. The lock covers the complete check and update within a process; a shared backend would need its own atomic operation. The limiter does not provide a distributed store.

Run `aflat test` for the main suite and `aflat -c test-custom.cfg test` for the custom-selector fixture.
