# Agent Note: Device authentication for remote Web clients

Status: proposed

English | [中文](2026-08-14-device-authentication-for-remote-clients.zh.md)

## Problem

The Web surface has a browser-trust fence and no authentication. The [browser-trust Agent Note](../../implemented/architecture/2026-07-28-api-browser-trust-boundary.md) closed the confused-deputy holes — DNS rebinding and cross-site POSTs — and recorded authentication as deliberately deferred: *"token minting/storage/rotation is real product surface; the fence closes the browser-deputy holes today without pre-deciding the auth design."* `packages/client/connection/src/api-request-trust.ts:12` states the same boundary in the code: *"Network reachability and authentication stay out of scope … this fence is not an auth layer."*

That deferral holds as long as reachability answers the question instead. It stops holding the moment a deployment is reachable from a network the operator does not control. `session.prompt` drives an agent that runs bash as the launching user; a caller that reaches `/api` from such a network owns the machine. Today the only thing standing between that caller and the agent is whether the `Host` header names a trusted authority — and `trustedHosts` is a list the operator widens themselves to make remote access work at all.

Two facts make this concrete rather than theoretical. `dsh web --trusted-host <authority>` exists and is documented, so widening the fence is a supported gesture with no compensating control. And a remote client that passes the fence still cannot reach the configuration plane: `PRIVILEGED_METHODS` (`packages/client/connection/src/index.ts:89-119`) pins settings, credentials, agent-preset management, and `llm.discoverModels` to loopback *because* no authentication exists to gate them properly. The pin is a placeholder for this note.

A field trial on 2026-08-14 established the shape of the gap. A phone reached a local `dsh web` over cellular through a tunnel, with a hand-written cookie-gating reverse proxy supplying the authentication the harness does not have. Session list, history, prompt, token-by-token streaming, and simultaneous desktop/phone updates all worked. The harness needed `--trusted-host` set to the tunnel hostname, and the two `describe` methods answered 403 throughout. Remove the external proxy and the same setup is an unauthenticated agent on the public internet.

## Proposal

Introduce **device authentication**: a credential a client presents to the harness, issued by an operator-initiated pairing gesture, revocable per device, and enforced at the carrier alongside the existing fence.

### What a device is

A device is one client installation holding one long-lived opaque token. It carries an id, an operator-supplied label, a creation time, and a last-seen time. It is not a user account: there is no login, no password, and no cross-device identity. A phone that pairs twice is two devices, and revoking one leaves the other working.

This is deliberately the smallest identity that supports the operations the problem demands — attribute a request, revoke one client, enumerate what has access.

### Where enforcement lives

Enforcement belongs in `client-connection`, in the three places that already call `isTrustedApiRequest`:

- `packages/client/connection/src/index.ts:165` — the `/api` HTTP route handler.
- `packages/client/connection/src/index.ts:184` — the WebSocket upgrade handler shared by `/api/events.mux` and `/api/events.host`.
- `packages/client/connection/src/index.ts:147` — the privileged-method gate inside the shared fetch handler.

It cannot live in a new plugin that wraps the route from outside. `WebServer` has no middleware chain and no pre-route hook (`packages/host/webserver/src/index.ts:94-115`), and `register`/`registerUpgrade` reject a duplicate path (`:96-98`, `:110-112`), so nothing can interpose on a route another plugin owns. Cross-cutting behavior on a route is the registrant's own responsibility — which is exactly how the trust fence itself is applied.

The authentication *decision*, however, does not belong to the carrier. A new capability seam owns it:

```
ctx.deviceAuth      Service Definition — identity, pairing, revocation
                    Provider: local, backed by settings + credentials
```

`client-connection` gains an optional injection. Without a mounted provider the request path is byte-for-byte what it is today; the fence alone decides. This mirrors the settings seam's posture (*"Without a mounted provider nothing changes for consumers"*) and keeps every composition that does not want authentication unchanged.

### The trust decision

With a provider mounted, a request reaching `/api` passes when **either** holds:

- The browser-trust fence passes **and** the request comes from loopback. Local use is unchanged; a user on the machine never pairs with themselves.
- The browser-trust fence passes **and** the request presents a valid device credential.

The fence is retained in both branches rather than replaced. It answers a question authentication does not: a rebound page in the operator's own browser can carry a valid device cookie, because the browser attaches cookies by destination, not by initiator. Authentication proves *who*; the fence proves *the page is talking to the server it believes it is talking to*. Dropping either leaves a hole the other does not cover.

An unauthenticated request receives 401 with no detail. A WebSocket upgrade without a credential is refused before protocol negotiation, reusing `rejectWebSocketUpgrade` (`packages/client/connection/src/websocket-downlink.ts:143-155`) with a 401 status.

### How the credential travels

A cookie, set once by a pairing redirect, `HttpOnly` and `SameSite=Strict`.

The field trial settled this empirically against the obvious alternative. A URL carrying credentials (`https://user:pass@host/`) is applied by a WebView to the initial navigation but not to the XHR and WebSocket requests the app issues afterwards. The page loads, every API call fails, and the UI reports "loading workspaces…" indefinitely — an authentication failure wearing the costume of a broken app. WeChat's WebView behaves this way, and a phone is a WebView-first environment. A cookie is attached to every same-origin request including the WebSocket upgrade, which is the property the downlinks require.

`SameSite=Strict` is chosen over `Lax` because no cross-site navigation should ever arrive authenticated; the pairing redirect is same-site by construction. `HttpOnly` keeps the token out of reach of any script the page loads.

A bearer header is additionally accepted for non-browser callers, which have no cookie jar and are not subject to the WebView constraint.

### Where the two halves are stored

Device metadata and the device secret are stored separately, following the split the credentials seam already mandates (`packages/credentials/credentials/README.md`: a settings section names a reference; *"the value behind that reference lives with a credential provider"*).

- **Metadata** — a `device-auth` settings namespace holding the device list: id, label, created, last seen, and the credential reference name. Enumerable, non-secret, safe for a configuration surface.
- **Secret** — one credentials entry per device, under a generated `CredentialRef`. The store is a flat `POSIX_NAME: string` mapping and its parser rejects any other shape (`packages/credentials/credentials-local/src/index.ts:154-186`), which the per-device reference satisfies.

The seam offers no enumeration (`packages/credentials/credentials-local/README.md`, Known Limitations: *"No enumeration"*), which is why the list lives in settings. Revocation unsets the credential and removes the metadata row; both must succeed for the revocation to be complete, and the credential is unset first so a partial failure leaves an unusable record rather than a live token with no record.

Stored secrets are hashed, never held in plaintext. The harness verifies a presented token against the stored hash; a leaked settings document or credentials file therefore does not yield a usable credential.

### Pairing

Pairing is operator-initiated from the machine, and only from the machine. The gesture proves physical possession — the same property the QR code in the field trial relied on — which is what lets an unauthenticated client become an authenticated one without an existing credential to authenticate the request.

`ctx.deviceAuth.issuePairing({ label })` mints a single-use code with a short expiry and returns a URL. A client that opens `<base>/__pair?code=<code>` within the window receives a device credential as a cookie and a redirect to the app root; the code is consumed on first use, expires unused, and is refused after either. This endpoint is registered by `client-connection` alongside its `/api` route, because it must sit inside the same carrier that will later enforce the credential.

The pairing URL is displayed as a QR code, which is the interaction the field trial validated on both a camera app and WeChat's scanner.

**The initiating surface is deferred to a second change.** A CLI entry point is the natural first one, and it is not free: `apps/cli/src/bin.ts:29-53` dispatches three modes — `profile`, `plugin`, `dump-config` — and `dsh web` is an alias for `--profile web`, so `dsh` is a profile launcher rather than a command set. A `dsh pair` invocation would be a fourth mode, and it would run in a *different process* from the serving harness, with no access to its memory. It would therefore have to reach the running instance over RPC — which is the surface being authenticated — or manipulate the on-disk stores directly and rely on the credential provider's hot reload (`packages/credentials/credentials-local/README.md`, "Hot reload") to publish the change. The second is workable and the first is circular. Choosing between them, and the Web-UI button that is the same RPC behind a settings affordance, is out of scope here: this note fixes the seam, the storage, and the enforcement, so either surface is a thin caller.

### What this does not do

`PRIVILEGED_METHODS` stays as it is. Unpinning the configuration plane requires deciding which devices may change settings and read credential state — an authorization question this note does not answer, having only established authentication. A paired device gains exactly the session surface, which is what the field trial exercised. The pin's comment should be updated to name authorization rather than authentication as the remaining blocker.

## Alternatives considered

- **A new plugin that wraps the `/api` route.** Rejected as structurally impossible, not merely undesirable: `WebServer` exposes no middleware seam and refuses duplicate route registration, so no plugin can interpose on a route `client-connection` owns. Recorded because it is the first design an author reaches for.

- **Reuse `anonymous-user-id` as the device identity.** Rejected. It is a telemetry correlator scoped to a harness home, explicitly *"not an authenticated account"* (`packages/identity/README.md:5`), shared by every process on that home, and stored in a world-readable bare file. It identifies an installation to a backend; it authenticates nobody to anything.

- **Store device records in `.credentials.yaml`.** Rejected by that document's own contract: *"A YAML mapping of credential reference to value, and nothing else"*, enforced by a parser that rejects every other shape. A device record is a structure, not a secret string. Splitting metadata into settings and the secret into credentials is what the seams are shaped for.

- **Public-key device identity with a challenge-response handshake.** Deferred rather than rejected. It is the right primitive for a transport that carries its own encryption — a Relay where the phone and the harness are the endpoints and the intermediary must learn nothing. Over HTTP to a server the client already trusts with plaintext, a hashed bearer credential achieves the same authentication with materially less surface. Building it here would mean building it twice, and the second one would be the one that matters.

- **Widen `trustedHosts` and rely on the network.** This is the status quo and the thing the note exists to replace. A hostname is not a secret, and the operator widening the fence is the same gesture as removing it.

- **Basic auth or a URL-embedded credential.** Rejected on evidence: the WebView behavior described above makes URL credentials fail on precisely the clients this feature targets, and the failure is silent enough to read as a product bug.

## Acceptance criteria

- With no `deviceAuth` provider composed, every existing request path behaves exactly as it does today, and the existing trust-fence tests pass unchanged.
- With a provider composed: a loopback request succeeds without a credential; a non-loopback request with a valid credential succeeds; a non-loopback request without one receives 401; a WebSocket upgrade without one is refused before negotiation.
- A revoked device's credential is refused on the next request, including a request on a WebSocket connection established before revocation.
- A pairing code is single-use and expires; a consumed or expired code is refused with no distinction between the two.
- The stored secret is a hash: a settings document and credentials file taken together do not yield a usable credential.
- A REAL-composition test boots the shipped Web composition through the Loader and exercises the authenticated and unauthenticated paths. `apps/web/tests/scaffold.ts:369-374` composes `bundle/base` and `bundle/web-app` patches and already carries a `remoteAuthority` option (`:271-276`) for the non-loopback path, which `apps/web/tests/remote-welcome.e2e.ts` uses; this work extends that scaffold rather than building a second one.
- `pnpm run doc-sync`, `pnpm run hygiene`, and per-file coverage on the new package pass.

## Risks

- **A cookie is a bearer credential.** Anything that reads it can use it. `HttpOnly` and `SameSite=Strict` close the script and cross-site paths, and the retained trust fence closes rebinding, but a device with a compromised browser profile is a compromised device. Revocation is the answer, which is why per-device revocation is in the first version rather than a later one.

- **No transport confidentiality.** The credential crosses whatever the deployment puts in front of the harness. Over plain HTTP on an untrusted network it is readable in transit, and the field trial's tunnel terminated TLS at a third party that could read every byte. This note authenticates the client to the harness; it does not make the channel private. That is the Relay's job, and until it exists a deployment must not treat authentication as sufficient for a hostile network.

- **Pairing depends on possession of the machine.** Anyone who can run the pairing gesture can pair a device. This is the intended trust model — it is the operator's machine — but it means a shared or unattended machine is a shared harness.

- **Storage is only as protected as the harness home.** `packages/credentials/credentials-local/README.md` is explicit that its file permissions stop other OS users and not the model: tool processes run as the same user and can read the store like any other file. Hashing the token limits what a read yields, and the same document names an OS-keychain provider as the deferred answer. A deployment that must keep device credentials away from its own agent does not get there with this note.

- **A second surface may want a different credential lifetime.** The design fixes one long-lived token per device with no expiry, on the reasoning that a phone the operator paired should keep working. A deployment wanting session-scoped credentials would need an expiry the seam does not currently model; adding one later is additive, but the absence is a deliberate choice rather than an oversight.
