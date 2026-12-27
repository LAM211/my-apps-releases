# Canonical IAFH control document — draft only

Files in `drafts/` are non-active examples. They are **not valid signed control documents**, must not be fetched by clients, and are not published as a live control endpoint. Placeholder hashes, size, host, key ID, and empty signature must be replaced only from an Owner-approved build/signing workflow. No signing key or artifact metadata was created.

## Contract

The closed-world schema is `iafh.update-control.v1`, matching the existing reference SDK. One document represents exactly one channel; publish separate signed documents for `beta` and `stable`. Both bind exact app ID and APK signer SHA-256, monotonic Android `versionCode`, monotonic `control_revision`, and paired `last_good_revision`. `OPTIONAL_UPDATE` requires HTTPS APK URL, SHA-256, exact byte count (1–512 MiB), and 1–10 exact lowercase DNS host allowlist entries. Ed25519 signature covers every field except `signature` using RFC 8785/JCS canonical UTF-8 bytes.

## Fast static HTTPS delivery specification

After separate Owner approval and free-tier verification, serve signed channel documents from a static HTTPS origin/CDN, not GitHub REST API. Canonical URL pattern:

- `https://<owner-approved-static-host>/control/com.pocketforge.dailycostsandtasks/beta.json`
- `https://<owner-approved-static-host>/control/com.pocketforge.dailycostsandtasks/stable.json`

The static host must provide TLS, edge caching, immutable versioned APK artifacts, and no dynamic database/API dependency for GET. Suggested cache policy: `Cache-Control: public, max-age=30, s-maxage=60, stale-while-revalidate=300`. Clients still verify signature, schema, channel, app ID, signer, host allowlist, digest, size, and monotonic counters. No hostname or hosting provider is selected or deployed.

## Rollback / recovery

1. Stop serving the defective control revision; retain the exact signed document and audit evidence.
2. Do not decrement `control_revision` or Android `versionCode`. Publish a new higher revision and higher versionCode containing a corrected build, signed with the already Owner-approved key and bound to the exact signer digest.
3. Preserve the previously verified last-good APK and paired version/revision in native durable state. Stage the new APK; verify HTTPS redirects/host allowlist, exact byte count, SHA-256, package/version, and signer before installation.
4. If startup health fails, restore the preserved last-good APK only through the reviewed native Android recovery path. At the bounded crash threshold, otherwise fail closed and show recovery instructions; do not claim silent downgrade is universally supported.
5. After the exact pending version/revision pair passes health checks, atomically advance the last-good pair and clear pending state.
6. `FORCE_UPDATE`, `KILL_SWITCH`, and `UNLOCK` remain disabled until the separate trusted Authority Core Tier-3 grant path is live and approved.

No release, signing, deployment, key generation, APK build, secret configuration, or merge is included.
