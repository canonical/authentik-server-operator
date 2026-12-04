# Observability Stack

## Purpose

Defines the Authentik Server charm's observability integrations — Loki log forwarding, Prometheus metrics scraping, Grafana dashboards, and tracing — so operators receive logs, metrics, dashboards, and traces for the workload out of the box.

## Requirements

### Requirement: Charm must integrate with Loki via LogForwarder

`charm.py` MUST instantiate `LogForwarder` from `charms.loki_k8s.v1.loki_push_api`
and bind it to the `logging` relation (`LOGGING_RELATION_NAME = "logging"`).
No explicit event wiring is required — `LogForwarder` handles forwarding passively.

#### Scenario: Log forwarding integration completes without error
- **GIVEN** the charm is deployed
- **WHEN** `juju integrate authentik-server:logging loki-k8s:logging` is run
- **THEN** the integration completes without errors and Authentik logs are forwarded to Loki

### Requirement: Charm must expose Prometheus metrics via MetricsEndpointProvider

`charm.py` MUST instantiate `MetricsEndpointProvider` from `charms.prometheus_k8s.v0.prometheus_scrape` targeting `*:{METRICS_PORT}` (9300) at `/metrics` on `PROMETHEUS_RELATION_NAME = "metrics-endpoint"`. The port MUST NOT be opened with `unit.open_port()` so metrics are only scraped pod-to-pod and not exposed unauthenticated via the Kubernetes Service.

#### Scenario: Prometheus metrics integration completes without error
- **GIVEN** the charm is deployed
- **WHEN** `juju integrate authentik-server:metrics-endpoint prometheus-k8s:metrics-endpoint` is run
- **THEN** Prometheus can scrape metrics from `/metrics` on port 9300

### Requirement: Charm must provide Grafana dashboard via GrafanaDashboardProvider

`charm.py` MUST instantiate `GrafanaDashboardProvider` from
`charms.grafana_k8s.v0.grafana_dashboard` bound to
`GRAFANA_RELATION_NAME = "grafana-dashboard"`.
A dashboard template MUST exist at
`src/grafana_dashboards/authentik-server.json.tmpl`.

#### Scenario: Grafana dashboard integration completes without error
- **GIVEN** `src/grafana_dashboards/authentik-server.json.tmpl` exists and the charm is deployed
- **WHEN** `juju integrate authentik-server:grafana-dashboard grafana-k8s:grafana-dashboard` is run
- **THEN** the dashboard template is sent to Grafana without errors

### Requirement: Charm must send traces to Tempo via TracingEndpointRequirer

`charm.py` MUST instantiate `TracingEndpointRequirer` (`protocols=["otlp_http"]`, `TRACING_RELATION_NAME = "tracing"`). `integrations.py` MUST implement `TracingIntegration` (`EnvVarConvertible`) returning `{}` when unready or `{"OTEL_EXPORTER_OTLP_ENDPOINT": <endpoint>}` when ready, merged in `_reconcile()`.

#### Scenario: Tracing env vars are absent when not integrated
- **GIVEN** no `tracing` relation exists
- **WHEN** `TracingIntegration.to_env_vars()` is called
- **THEN** an empty dict `{}` is returned

#### Scenario: Tracing env vars are set when endpoint is ready
- **GIVEN** a `tracing` relation is established and the endpoint is available
- **WHEN** `TracingIntegration.to_env_vars()` is called
- **THEN** `{"OTEL_EXPORTER_OTLP_ENDPOINT": "<endpoint-url>"}` is returned

#### Scenario: Tracing integration connects without error
- **GIVEN** the charm is deployed
- **WHEN** `juju integrate authentik-server:tracing tempo-coordinator-k8s:tracing` is run
- **THEN** the integration completes and the OTLP endpoint env var is passed to the workload

### Requirement: Prometheus and Loki alert rule files must exist

The charm source MUST contain `src/prometheus_alert_rules/authentik_server_unavailable.rule` (`AuthentikServerUnavailable-multiple`, `AuthentikServerUnavailable-all`), `src/prometheus_alert_rules/authentik_server_http_errors.rule` (`AuthentikServerHigh5xxRate`), and `src/loki_alert_rules/authentik_server_high_severity_log.rule` (`HighFrequencyHighSeverityLog`).

#### Scenario: Alert rule files are present in the charm
- **GIVEN** the charm is packed with `charmcraft pack`
- **WHEN** the resulting archive is inspected
- **THEN** all alert rule files are present at their expected paths

### Requirement: Observability relation name constants must be defined in src/constants.py

`src/constants.py` MUST export the following constants so that `charm.py` can
reference relation names without string literals:

```python
LOGGING_RELATION_NAME = "logging"
PROMETHEUS_RELATION_NAME = "metrics-endpoint"
GRAFANA_RELATION_NAME = "grafana-dashboard"
TRACING_RELATION_NAME = "tracing"
```

#### Scenario: Constants are importable and match charmcraft.yaml relation names
- **GIVEN** the constants are defined in `src/constants.py`
- **WHEN** each constant is compared against the corresponding relation name in `charmcraft.yaml`
- **THEN** all values match
