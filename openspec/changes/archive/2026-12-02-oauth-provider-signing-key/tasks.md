# Tasks

## 1. Constants

- [x] 1.1 Add `SIGNING_KEY_CACHE_PEER_KEY = "signing_key_cache"` in `src/constants.py`, leaving `OAUTH_CACHE_SCHEMA_VERSION` at `2` (the `config_hash` change invalidates existing cache entries).

## 2. Authentik API Client

- [x] 2.1 Add `get_signing_key_uuid()` to `AuthentikAPI` in `src/authentik_api.py` to query `/api/v3/crypto/certificatekeypairs/` with the `has_key=true` and `key_type=rsa` filters, prefer `"authentik Self-signed Certificate"`, fall back to the first RSA keypair whose serialized `private_key_available` is `true`, and raise `AuthentikNotFoundError` when none exists.
- [x] 2.2 Add a required `signing_key` parameter to `_provider_payload()`, `create_oauth_provider()`, and `update_oauth_provider()` in `src/authentik_api.py`, and always include `"signing_key": signing_key` in the request payload.

## 3. OAuth Reconciler

- [x] 3.1 Resolve and cache `signing_key` in `PeerData` under `SIGNING_KEY_CACHE_PEER_KEY` inside `OauthReconciler.reconcile()` in `src/oauth.py`, and clear it alongside the flow caches in `_invalidate_resolved_caches()` on `AuthentikRequestValidationError` and `AuthentikNotFoundError`.
- [x] 3.2 Pass `signing_key` through `_sync_relation()` and `_sync_authentik_objects()` to `create_oauth_provider()` and `update_oauth_provider()`, and include `signing_key` in `config_hash` in `src/oauth.py`.

## 4. Unit Tests

- [x] 4.1 Update `tests/unit/test_authentik_api.py` to test `get_signing_key_uuid()` (default self-signed preference, fallback keypair, no usable RSA keypair error, serialized `private_key_available`/`key_type` fixtures) and verify `signing_key` in OAuth2 provider create/update payloads.
- [x] 4.2 Update `tests/unit/test_oauth.py` to test signing-key caching, cache invalidation on `AuthentikNotFoundError`/`AuthentikRequestValidationError`, `signing_key` propagation on provider creation/update, signing-key resolution failure in `reconcile()`, and automatic re-sync of cache entries hashed before signing-key assignment.
- [x] 4.3 Run `tox -e fmt,lint,unit` and verify all checks pass.
