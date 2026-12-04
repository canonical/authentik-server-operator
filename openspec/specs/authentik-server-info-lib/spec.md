# authentik-server-info-lib Specification

## Purpose

The `authentik-server-info` library defines the provider/requirer contract by which the Authentik Server charm shares its API endpoint and control-plane API token with in-model consumers (such as the LDAP outpost). It specifies how the leader publishes the Authentik host and a Juju-secret-backed API token, how consumers resolve that token, and the library revisioning discipline that lets consumers detect contract changes.
## Requirements
### Requirement: AuthentikServerInfoProvider must publish host and credentials to relation databag

`lib/charms/authentik_server/v0/authentik_server_info.py` MUST implement `AuthentikServerInfoProvider` so the leader idempotently creates/updates an `authentik-api-token` Juju secret (containing only `api-token`), grants/revokes it on relations, and writes `authentik_host` and `authentik_token_secret_id` to the app databag (no bootstrap secret/fields; no-op on non-leader).

#### Scenario: Provider publishes the api-token contract on relation joined
- **GIVEN** an `authentik-server-info` relation is joined and the unit is leader
- **WHEN** the leader publishes the host and API token
- **THEN** the provider app databag contains `authentik_host` and `authentik_token_secret_id`, the granted secret contains only `api-token`, and no bootstrap-password secret or `bootstrap-token` key is present

#### Scenario: Publication is idempotent
- **GIVEN** publication has already occurred once
- **WHEN** it runs again with the same inputs
- **THEN** no `SecretAlreadyExistsError` is raised and the databag values remain correct

#### Scenario: Non-leader skips publish
- **GIVEN** the current unit is not the leader
- **WHEN** publication is attempted
- **THEN** it returns without error and no secrets or databag entries are created

### Requirement: AuthentikServerInfoRequirer must read host and credentials from relation databag

`AuthentikServerInfoRequirer` MUST expose the Authentik `host` and the `api-token` value when the relation is complete, and MUST report not-ready (returning no server-info data) when any required field is missing. Readiness MUST NOT require a bootstrap password.

#### Scenario: Requirer reports not-ready without a complete relation
- **GIVEN** no complete `authentik-server-info` relation exists
- **WHEN** the requirer is queried
- **THEN** it reports not-ready and returns no server-info data

#### Scenario: Requirer resolves api-token when the relation is complete
- **GIVEN** the provider has written `authentik_host` and `authentik_token_secret_id` and granted the token secret
- **WHEN** the requirer is queried
- **THEN** it returns the correct host and resolves the token from `api-token` with no dependency on a bootstrap password

#### Scenario: on.ready fires when host and token secret id are present
- **GIVEN** the requirer observes `relation_changed`
- **WHEN** the provider writes `authentik_host` and `authentik_token_secret_id`
- **THEN** the requirer ready event is emitted

### Requirement: LIBPATCH must be incremented after changes to authentik_server_info library

Any modification to `lib/charms/authentik_server/v0/authentik_server_info.py` MUST
increment the `LIBPATCH` constant so consumers can detect the update.

#### Scenario: LIBPATCH is incremented
- **GIVEN** the library file has been modified
- **WHEN** the file is inspected
- **THEN** the `LIBPATCH` value is greater than before the change

