# Proposal

## Why

OAuth2 providers created by `authentik-server-operator` omit `signing_key` when calling the Authentik REST API. Authentik defaults `signing_key` to `null` and signs tokens with symmetric `HS256` without a `kid` header. Relying parties that validate tokens via JWKS (such as MongoDB `MONGODB-OIDC`) reject these tokens.

## What Changes

- Resolve a default asymmetric signing keypair UUID from the Authentik certificate keypairs API in `src/authentik_api.py`.
- Include `signing_key` in the OAuth2 provider create and update payloads in `src/authentik_api.py`.
- Cache the resolved signing keypair UUID in peer data and include it in the relation configuration hash in `src/oauth.py`.
- Add `SIGNING_KEY_CACHE_PEER_KEY` in `src/constants.py` so existing providers receive the signing key when `config_hash` changes on reconciliation.

## Capabilities

### New Capabilities

- None.

### Modified Capabilities

- `oauth-relation`: Require every managed OAuth2 provider to configure an asymmetric signing key so Authentik issues `RS256` tokens with a `kid` and populates JWKS.

## Non-goals

- Expose a Juju configuration option or action to manage custom signing certificates.
- Rotate or generate new Authentik certificate keypairs from the charm.
- Modify `oauth` relation databag fields or `jwks_endpoint` format.

## Impact

- Affected code: `src/authentik_api.py`, `src/oauth.py`, `src/constants.py`, `tests/unit/test_authentik_api.py`, `tests/unit/test_oauth.py`.
- Upgrade behavior: Including `signing_key` in `config_hash` invalidates existing cached entries and triggers a one-time update of existing managed OAuth2 providers to attach the default signing key.
