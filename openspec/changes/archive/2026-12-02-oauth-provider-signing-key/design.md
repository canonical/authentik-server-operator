# Design

## Context

See `proposal.md` for motivation. Currently, `src/authentik_api.py` builds OAuth2 provider payloads in `_provider_payload()` without `signing_key`, and `src/oauth.py` resolves and caches only `authorization_flow` and `invalidation_flow` in peer data before calling `_sync_relation()`.

## Goals / Non-Goals

**Goals:**
- Resolve a valid Authentik signing keypair UUID automatically from `/api/v3/crypto/certificatekeypairs/`.
- Attach `signing_key` on both OAuth2 provider creation and updates.
- Re-synchronize existing providers automatically when the charm upgrades.

**Non-Goals:**
- User-configurable signing key selection via Juju config.
- Creating or rotating certificates in Authentik from the charm.

## Decisions

### 1. Signing keypair resolution order
Add `get_signing_key_uuid()` to `AuthentikAPI` in `src/authentik_api.py`, querying `GET /api/v3/crypto/certificatekeypairs/` via `_get_paginated` with the `has_key=true` and `key_type=rsa` query filters (`CertificateKeyPairFilter`), keeping only results whose serialized `private_key_available` is `true` and whose `key_type` is `rsa` (re-checked client-side in case the server ignores the filter):
- Prefer the default bootstrap keypair named `"authentik Self-signed Certificate"`.
- Otherwise, select the first RSA keypair with a private key.
- Raise `AuthentikNotFoundError` if no RSA keypair with a private key exists.

**Rationale:** Authentik creates `"authentik Self-signed Certificate"` at bootstrap. Preferring it matches Authentik UI defaults while falling back to any valid RSA keypair handles environments where the default certificate was renamed or replaced. Constraining to RSA is required: `JWTAlgorithms.from_private_key` rejects Ed25519/Ed448/DSA, and only RSA yields `RS256` as specified in `specs/oauth-relation/spec.md`. `has_key` is only a query filter; the serializer emits `private_key_available`, so the client filters on that field.

### 2. Peer-data caching and invalidation
Cache the resolved UUID in peer data under `SIGNING_KEY_CACHE_PEER_KEY = "signing_key_cache"` in `src/constants.py`, matching `AUTHORIZATION_FLOW_CACHE_PEER_KEY` and `INVALIDATION_FLOW_CACHE_PEER_KEY` in `src/oauth.py`. Clear it in `_invalidate_resolved_caches()` when `AuthentikRequestValidationError` or `AuthentikNotFoundError` occurs during reconciliation.

**Rationale:** Avoids repeated `/api/v3/crypto/certificatekeypairs/` API calls on every hook. The invalidation path only recovers stale caches: Authentik nulls `OAuth2Provider.signing_key` (`on_delete=SET_NULL`) when the certificate is deleted out-of-band without a failing write, so a steady state short-circuits on `config_hash` and is detected only when an unrelated relation change next triggers the failing `PUT`.

### 3. Config hash inclusion
Include `signing_key` in the `config_hash` input string in `OauthReconciler._sync_relation()` and leave `OAUTH_CACHE_SCHEMA_VERSION` at `2` in `src/constants.py`.

**Rationale:** Existing relations cached under schema version `2` were hashed without `signing_key`; including it changes every entry's hash, forcing a one-time idempotent `PUT` update on existing providers (preserving `client_id`, `client_secret`, and `pk`) without deleting or recreating them. A schema-version bump would invalidate the same entries again, so it is redundant.

## Risks / Trade-offs

- **Upgrading existing providers:** The changed `config_hash` triggers a `PUT` to `/api/v3/providers/oauth2/{pk}/` for every existing relation on the first reconcile after upgrade. This is idempotent and non-destructive.
- **Custom operator-assigned signing keys:** Because `config_hash` tracks the charm-resolved `signing_key` and `_provider_payload` sets it on `PUT`, future config changes will overwrite a manually chosen `signing_key` in Authentik. This is acceptable while custom signing-key selection is a non-goal.
