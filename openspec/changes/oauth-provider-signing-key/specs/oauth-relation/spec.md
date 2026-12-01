# Spec Delta

## ADDED Requirements

### Requirement: OAuth2 Provider Signing Key

The Authentik Server charm SHALL assign an asymmetric signing keypair to every managed OAuth2 provider so Authentik signs tokens with `RS256`, includes a `kid` header, and publishes the matching public key at `jwks_endpoint`.

#### Scenario: Creating a new OAuth2 provider
- **WHEN** the charm creates an OAuth2 provider for an active `oauth` relation
- **THEN** the charm MUST resolve an available signing keypair from Authentik and include `signing_key` in the provider creation request

#### Scenario: Upgrading or updating an existing OAuth2 provider
- **WHEN** the charm reconciles an active `oauth` relation whose cached schema predates signing-key synchronization or whose configuration changed
- **THEN** the charm MUST update the Authentik OAuth2 provider with the resolved `signing_key`

#### Scenario: No signing keypair is available
- **WHEN** Authentik returns no certificate keypair with a private key
- **THEN** reconciliation SHALL fail with an explicit error instead of creating a provider with `signing_key` set to `null`

#### Scenario: Cached signing keypair becomes stale
- **WHEN** a provider write fails validation or not-found because the cached signing keypair UUID no longer exists in Authentik
- **THEN** the charm SHALL clear the cached signing keypair UUID so the next reconciliation resolves a valid keypair
