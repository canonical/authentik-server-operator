# authentik_cluster Library

## Purpose

Defines the `authentik-cluster` library contract by which the Authentik Server charm shares cluster-formation data (such as the shared secret key and database configuration) with Authentik worker units, and the `LIBPATCH` revisioning discipline consumers rely on to detect updates.

## Requirements

### Requirement: AuthentikClusterProvider must publish cluster data to the relation databag

`lib/charms/authentik_server/v0/authentik_cluster.py` MUST implement `AuthentikClusterProvider` so `update_relations_app_data()` idempotently updates the `authentik-secret-key` Juju secret (`secret-key`, `db-password`), grants it, and writes `ProviderData` excluding sensitive fields. It MUST emit `on.ready` on `relation_created` and revoke/delete secrets on `relation_broken`.

#### Scenario: Provider publishes cluster data on relation created
- **GIVEN** an `authentik-cluster` relation is created and the unit is leader
- **WHEN** `AuthentikClusterProvider.update_relations_app_data()` is called
- **THEN** the Juju secret labelled `authentik-secret-key` is created, granted to the relation, and `secret_key_secret_id` appears in the provider app databag

#### Scenario: No credential is written in plaintext to the databag
- **GIVEN** `update_relations_app_data()` has been called with a secret key and a database password
- **WHEN** the provider app databag is inspected
- **THEN** it contains neither value, and both are retrievable only from the granted Juju secret

#### Scenario: update_relations_app_data is idempotent
- **GIVEN** `update_relations_app_data()` has already been called once
- **WHEN** it is called again
- **THEN** no error is raised and the existing secret's content is updated in place

#### Scenario: Non-leader skips write
- **GIVEN** the current unit is not the leader
- **WHEN** `update_relations_app_data()` is called
- **THEN** the method returns without error and no secret is created or modified

### Requirement: AuthentikClusterRequirer must resolve cluster data from the granted Juju secret

`AuthentikClusterRequirer` MUST implement `get_secret_key()`, `get_database_config()`, and `get_server_version()` reading from the granted Juju secret (`None` if missing or not ready), and `is_ready()`. It MUST emit `on.cluster_changed` on `relation_changed` whenever the provider app databag is non-empty, and `on.cluster_removed` on `relation_broken`.

#### Scenario: get_secret_key returns None without relation
- **GIVEN** no `authentik-cluster` relation exists
- **WHEN** `get_secret_key()` is called
- **THEN** `None` is returned

#### Scenario: get_secret_key returns value when relation is ready
- **GIVEN** an `authentik-cluster` relation exists and the provider has written `secret_key_secret_id` and granted the secret
- **WHEN** `get_secret_key()` is called
- **THEN** the correct secret key string is returned

#### Scenario: cluster_changed fires on relation_changed
- **GIVEN** the requirer is observing `relation_changed`
- **WHEN** the provider writes a non-empty app databag
- **THEN** `AuthentikClusterRequirerEvents.cluster_changed` is emitted

### Requirement: LIBPATCH must be incremented after changes to authentik_cluster library

Any modification to `lib/charms/authentik_server/v0/authentik_cluster.py` MUST
increment the `LIBPATCH` constant so consumers can detect the update.

#### Scenario: LIBPATCH is incremented
- **GIVEN** the library file has been modified
- **WHEN** the file is inspected
- **THEN** the `LIBPATCH` value is greater than before the change
