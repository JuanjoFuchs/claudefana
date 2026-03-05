# AGENTS.md

Docker-based observability stack for Claude Code. 4 services (OTEL Collector, Prometheus, Loki, Grafana) + optional usage exporter. Ships a 26-panel Grafana dashboard. Currently the public personal-use repo; enterprise variant is separate.

**CRITICAL: You MUST read the required files BEFORE taking action.** This is not optional.

## Required Reading by Task

| User asks about... | READ THIS FIRST | Then act |
|---|---|---|
| Understanding the project | @PROJECT_UNDERSTANDING.md | Explore codebase |
| Adding/modifying dashboard panels | @PROJECT_UNDERSTANDING.md (dashboard section) | Use grep/targeted reads on `dashboards/claude-code-dashboard.json` — never load the full file |
| Changing OTEL pipeline (receivers, processors, exporters) | @otel-collector-config.yaml | Edit collector config |
| Changing metrics scrape targets or alert rules | @prometheus.yml, @prometheus-alerts/prometheus-alerts.yml | Edit Prometheus config |
| Modifying the usage exporter | @claude-usage-exporter.py | Edit Python script |
| Adding/removing Docker services | @docker-compose.otel.yaml | Edit compose file |
| Grafana provisioning (datasources, dashboard loading) | @grafana-datasources.yml, @grafana-dashboards.yml | Edit provisioning YAML |

**Do not skip this step.** Read the linked file first, then act.

## Architecture

```
Claude Code ──OTLP──▶ OTEL Collector ──▶ Prometheus (:9090) ──▶ Grafana (:3000)
                            │
                            ▼
                       Loki (:3100) ────────────────────────▶ Grafana
```

- **OTEL Collector** — receives OTLP on :4317 (gRPC) / :4318 (HTTP), converts logs→metrics via `count` + `signaltometrics` connectors, exports to Prometheus + Loki
- **Prometheus** — scrapes collector (:8889) + usage exporter (:9100), stores time-series, evaluates alert rules
- **Loki** — stores structured log events (`api_request`, `tool_decision`, `tool_result`)
- **Grafana** — auto-provisioned datasources + dashboard from `dashboards/`

## Conventions

- Compose file: `docker compose -f docker-compose.otel.yaml up -d`.
- Dashboard JSON lives in `dashboards/claude-code-dashboard.json`. It is large — **never read the full file**. Use grep to find the panel/section, then make targeted edits. Do not edit via the Grafana UI.
- Python scripts have zero external dependencies — stdlib only. Keep it that way.
- Prometheus alert rules go in `prometheus-alerts/`. Prometheus auto-loads `*.yml` from that directory.
- Config files are mounted read-only (`:ro`) into containers. Changes require `docker compose restart <service>`.
- No secrets in the repo. Credentials mount from host paths via compose volume binds.

## Workflow

```
1. READ    → Check the routing table above, read required files
2. SEARCH  → grep/glob for related config or code
3. PLAN    → Propose approach before making changes
4. IMPLEMENT → Edit existing files, follow conventions above
5. VERIFY  → docker compose config (validates compose), or restart stack and check logs
```

## Current State

- Stack works end-to-end: Claude Code → OTEL Collector → Prometheus/Loki → Grafana
- Dashboard has 26 panels across 8 rows
- Usage exporter reads credentials from env var, macOS Keychain, or `~/.claude/.credentials.json` — optional, dashboard works without it
- No CI/CD — manual `docker compose up`
- No tests — config-heavy project, validation is "start the stack and check Grafana"
