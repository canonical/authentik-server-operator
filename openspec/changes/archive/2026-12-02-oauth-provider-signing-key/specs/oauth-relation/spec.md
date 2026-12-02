# Spec Delta

## ADDED Requirements

### Requirement: OAuth2 Provider Signing Key

The Authentik Server charm SHALL assign an asymmetric signing keypair to every managed OAuth2 provider.
Authentik SHALL sign tokens with `RS256`.
Authentik SHALL include a `kid` header in each token.
Authentik SHALL publish the matching public key at `jwks_endpoint`.

#### Scenario: Creating a new OAuth2 provider
- **WHEN** the charm creates an OAuth2 provider for an active `oauth` relation
- **THEN** the charm MUST resolve one signing keypair from Authentik.
- **THEN** the charm MUST include `signing_key` in the provider creation request.

#### Scenario: Upgrading or updating an existing OAuth2 provider
- **WHEN** the charm reconciles an active `oauth` relation whose cache entry predates signing-key assignment (configuration hash mismatch)
- **THEN** the charm MUST update the Authentik OAuth2 provider with the resolved `signing_key`.

#### Scenario: Updating a changed OAuth2 relation configuration
- **WHEN** the charm reconciles an active `oauth` relation with a changed configuration
- **THEN** the charm MUST update the Authentik OAuth2 provider with the resolved `signing_key`.

#### Scenario: No signing keypair is available
- **WHEN** Authentik returns no RSA certificate keypair with a private key
- **THEN** reconciliation SHALL fail with an explicit error.
- **THEN** the charm SHALL NOT create a provider with `signing_key` set to `null`.

#### Scenario: Cached signing keypair becomes stale
- **WHEN** a provider write fails validation or returns not-found
- **THEN** the charm SHALL clear the cached signing keypair UUID.
- **THEN** the next reconciliation resolves a valid keypair.
