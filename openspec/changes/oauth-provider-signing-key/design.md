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
Add `get_signing_key_uuid()` to `AuthentikAPI` in `src/authentik_api.py`, querying `GET /api/v3/crypto/certificatekeypairs/` via `_get_paginated` (with `has_key=true` or filtering `has_key` on results):
- Prefer the default bootstrap keypair named `"authentik Self-signed Certificate"` when present with `has_key == True`.
- Otherwise, select the first keypair with `has_key == True`.
- Raise `AuthentikNotFoundError` if no keypair has a private key.

**Rationale:** Authentik creates `"authentik Self-signed Certificate"` at bootstrap. Preferring it matches Authentik UI defaults while falling back to any valid keypair handles environments where the default certificate was renamed or replaced.

### 2. Peer-data caching and invalidation
Cache the resolved UUID in peer data under `SIGNING_KEY_CACHE_PEER_KEY = "signing_key_cache"` in `src/constants.py`, matching `AUTHORIZATION_FLOW_CACHE_PEER_KEY` and `INVALIDATION_FLOW_CACHE_PEER_KEY` in `src/oauth.py`. Clear it in `_invalidate_flow_caches()` (or a unified `_invalidate_resolved_caches()` helper) when `AuthentikRequestValidationError` or `AuthentikNotFoundError` occurs during reconciliation.

**Rationale:** Avoids repeated `/api/v3/crypto/certificatekeypairs/` API calls on every hook while self-healing if an admin deletes or replaces the certificate out-of-band.

### 3. Cache schema bump and hash inclusion
Include `signing_key` in the `config_hash` input string in `OauthReconciler._sync_relation()` and increment `OAUTH_CACHE_SCHEMA_VERSION` from `2` to `3` in `src/constants.py`.

**Rationale:** Existing relations cached at schema version `2` have `signing_key: null` in Authentik. Bumping `OAUTH_CACHE_SCHEMA_VERSION` forces a one-time `PUT` update on existing providers without deleting or recreating them (preserving `client_id`, `client_secret`, and `pk`).

## Risks / Trade-offs

- **Upgrading existing providers:** Bumping `OAUTH_CACHE_SCHEMA_VERSION` triggers a `PUT` to `/api/v3/providers/oauth2/{pk}/` for every existing relation on the first reconcile after upgrade. This is idempotent and non-destructive.
- **Custom operator-assigned signing keys:** Because `config_hash` tracks the charm-resolved `signing_key` and `_provider_payload` sets it on `PUT`, future config changes will overwrite a manually chosen `signing_key` in Authentik. This is acceptable while custom signing-key selection is a non-goal.
