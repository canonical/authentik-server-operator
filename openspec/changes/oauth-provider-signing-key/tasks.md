# Tasks

## 1. Constants

- [x] 1.1 Add `SIGNING_KEY_CACHE_PEER_KEY = "signing_key_cache"` and increment `OAUTH_CACHE_SCHEMA_VERSION` from `2` to `3` in `src/constants.py`.

## 2. Authentik API Client

- [x] 2.1 Add `get_signing_key_uuid()` to `AuthentikAPI` in `src/authentik_api.py` to query `/api/v3/crypto/certificatekeypairs/`, prefer `"authentik Self-signed Certificate"` with `has_key == True`, fall back to the first keypair with `has_key == True`, and raise `AuthentikNotFoundError` when none exists.
- [x] 2.2 Add `signing_key` parameter to `_provider_payload()`, `create_oauth_provider()`, and `update_oauth_provider()` in `src/authentik_api.py`, and include `"signing_key": signing_key` in the request payload.

## 3. OAuth Reconciler

- [x] 3.1 Resolve and cache `signing_key` in `PeerData` under `SIGNING_KEY_CACHE_PEER_KEY` inside `OauthReconciler.reconcile()` in `src/oauth.py`, and clear it alongside flow caches on `AuthentikRequestValidationError` and `AuthentikNotFoundError`.
- [x] 3.2 Pass `signing_key` through `_sync_relation()` and `_sync_authentik_objects()` to `create_oauth_provider()` and `update_oauth_provider()`, and include `signing_key` in `config_hash` in `src/oauth.py`.

## 4. Unit Tests

- [x] 4.1 Update `tests/unit/test_authentik_api.py` to test `get_signing_key_uuid()` (default self-signed preference, fallback keypair, missing private key error) and verify `signing_key` in OAuth2 provider create/update payloads.
- [x] 4.2 Update `tests/unit/test_oauth.py` to test signing-key caching, cache invalidation on `AuthentikNotFoundError`/`AuthentikRequestValidationError`, `signing_key` propagation on provider creation/update, and automatic re-sync from schema version `2` to `3`.
- [x] 4.3 Run `tox -e fmt,lint,unit` and verify all checks pass.
