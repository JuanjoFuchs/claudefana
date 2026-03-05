# Project Understanding — claudefana

> Claude + Grafana — personal observability for Claude Code.

## Overview

claudefana is a Docker-based observability stack that gives individual developers real-time visibility into their Claude Code usage: costs, token consumption, tool calls, cache efficiency, and rate limit utilization. It receives native OpenTelemetry (OTEL) signals emitted by Claude Code and presents them through a pre-built Grafana dashboard.

This is the **public core** repo — the personal, single-user stack. An enterprise variant (`claudefana-enterprise`) adds multi-user features like Microsoft Graph user enrichment and Jira/Tempo integration.

## Architecture

```
Claude Code  ──OTLP──▶  OTEL Collector  ──▶  Prometheus (metrics)
                              │                      │
                              ▼                      ▼
                         Loki (logs)             Grafana
                                                   ▲
                                                   │
                         claude-usage-exporter ─────┘
                         (optional, scrapes Anthropic Usage API)
```

**4 core services** (via Docker Compose) plus 1 optional exporter:

| Service | Image | Port | Role |
|---------|-------|------|------|
| otel-collector | `otel/opentelemetry-collector-contrib` | 4317 (gRPC), 4318 (HTTP), 8889 | Receives OTLP telemetry, converts logs→metrics, exports to Prometheus + Loki |
| prometheus | `prom/prometheus` | 9090 | Time-series metrics storage, scrapes collector + usage exporter |
| loki | `grafana/loki` | 3100 | Log aggregation for Claude Code events |
| grafana | `grafana/grafana` | 3000 | Dashboard UI, auto-provisioned datasources + dashboard |
| claude-usage-exporter | `python:3-slim` (script) | 9100 | Optional — scrapes Anthropic Usage API for rate limit gauges |

## File Structure

```
claudefana/
├── docker-compose.otel.yaml        # Main stack (5 services, 2 named volumes)
├── otel-collector-config.yaml      # Collector receivers, processors, connectors, exporters, pipelines
├── prometheus.yml                  # Scrape configs (collector, usage exporter, self)
├── prometheus-alerts/
│   └── prometheus-alerts.yml       # Alert rules (usage limits, burn rate, cache, infra)
├── grafana-datasources.yml         # Auto-provision Prometheus + Loki datasources
├── grafana-dashboards.yml          # Auto-provision dashboard from file
├── dashboards/
│   └── claude-code-dashboard.json  # 26-panel Grafana dashboard (8 rows)
├── claude-usage-exporter.py        # Prometheus exporter for Anthropic Usage API limits
├── docs/
│   └── screenshot.png              # Dashboard screenshot
├── .env.example                    # Environment template (GF_SECURITY_ADMIN_PASSWORD)
├── .gitignore
└── README.md
```

## OTEL Collector Pipeline

The collector is the central processing engine. It uses two connectors to convert log events into Prometheus metrics:

### Receivers
- **OTLP gRPC** (`:4317`) and **OTLP HTTP** (`:4318`) — receive native Claude Code telemetry

### Connectors (Logs → Metrics)
- **`count`** — counts log events by type, producing:
  - `claude_code_api_requests_total` (by model, session, user)
  - `claude_code_tool_calls_total` (by tool_name)
  - `claude_code_user_prompts_total` (by session)
- **`signaltometrics`** — extracts numeric attributes from log events, producing:
  - `claude_code_cost_usd_total`, `claude_code_input_tokens_total`, `claude_code_output_tokens_total`
  - `claude_code_cache_read_tokens_total`, `claude_code_cache_creation_tokens_total`
  - `claude_code_request_duration_ms`

### Processors
- Memory limiter (512 MiB), batch processor (100 items / 5s timeout), resource enrichment

### Exporters
- **Prometheus** (`:8889`) — scraped by Prometheus (delta→cumulative conversion enabled)
- **Loki** — receives structured log events

### Native Claude Code OTEL Metrics (passthrough)
These are emitted directly by Claude Code and forwarded to Prometheus without transformation:
- `claude_code_cost_usage_USD_total` — cumulative cost by model/session/user
- `claude_code_token_usage_tokens_total` — tokens by type (input/output/cacheRead/cacheCreation)
- `claude_code_active_time_seconds_total` — active CLI time
- `claude_code_session_count_total` — session starts
- `claude_code_lines_of_code_count_total` — lines added/removed
- `claude_code_code_edit_tool_decision_total` — edit accept/reject decisions by tool/language

## Grafana Dashboard

**26 panels across 8 rows**, auto-provisioned from JSON.

### Row 1: Overview (8 stat panels)
- Total Cost (USD)
- Sessions
- Prompts Sent
- Active Time
- Commits
- Cost per Prompt
- Cost per Session
- Cost per Commit

### Row 2: Cost & Tokens (4 panels)
- Model Mix (donut)
- Token Usage by Type
- Token Usage by Model
- Cache Hit Ratio (gauge)

### Row 3: Activity (4 panels)
- Tool Usage
- Requests by Model
- API Latency by Model
- Tool Call Weight

### Row 4: Code & Edits (4 panels)
- Edits by Language (donut)
- Terminal / IDE distribution
- Lines of Code
- Edit Accept Rate

### Row 5: Session Activity (6 panels, 2 sub-rows)
- Sessions Per Day
- Active Time Per Day
- Cost Per Session Trend
- Lines Per Dollar
- User Prompts Over Time
- Lines of Code Over Time

### Row 6: Usage Limits (1 gauge)
- Rate Limit Utilization — 5 gauges: 5h rolling, 7d all models, 7d Sonnet, 7d Opus, extra monthly (requires usage exporter)

### Row 7: Event Log (1 Loki logs panel)
- Event Stream — raw Claude Code events

## Alert Rules

Multi-tiered alerting in `prometheus-alerts.yml`:

| Alert | Condition | Severity |
|-------|-----------|----------|
| 5h rolling limit 70%/85%/95% | Usage utilization thresholds | warning/critical/critical |
| 7d all-models 70%/85% | Weekly usage thresholds | warning/critical |
| 7d Sonnet-only 70% | Sonnet-specific usage | warning |
| High burn rate | >20% per hour consumption | warning |
| Low cache efficiency | Cache hit ratio <50% | info |
| Usage exporter down | Exporter not responding | warning |
| No API activity | No requests for 30+ min | info |

## Usage Exporter (claude-usage-exporter.py)
Prometheus exporter (HTTP server on `:9100`) that queries the Anthropic OAuth Usage API and exposes:
- `claude_code_usage_utilization` — current % of each rate limit
- `claude_code_usage_resets_at` — Unix timestamp of next limit reset
- `claude_code_usage_scrape_success` — scrape health (1/0)

Credentials are resolved in priority order: `CLAUDE_OAUTH_TOKEN` environment variable > macOS Keychain (`Claude Code-credentials`) > credentials file (`~/.claude/.credentials.json`).

Caches results for 60 seconds to avoid API abuse. Serves `/metrics` and `/health` endpoints.

## Quick Start

1. Add OTEL env vars to `~/.claude/settings.json` (enable telemetry, set OTLP endpoint to `http://localhost:4317`)
2. `docker compose -f docker-compose.otel.yaml up -d`
3. Open Grafana at `http://localhost:3000` (admin/admin)
4. Restart Claude Code — metrics flow within seconds

## Known Limitations

1. **Thinking tokens not in OTEL** — can be 3–10x visible output, counts toward limits ([#16943](https://github.com/anthropics/claude-code/issues/16943))
2. **No project/repo context** — no label indicating which codebase a session targets
3. **Usage limits only via API** — requires the optional exporter, not native OTEL ([#16942](https://github.com/anthropics/claude-code/issues/16942))
4. **Single-user scope** — no team/department labels; see claudefana-enterprise for org-level features
5. **No outcome data** — tokens/cost/time are inputs, not outputs (PRs, commits, bugs fixed)

## Relationship to Enterprise Variant

This repo is the **personal core stack**. The enterprise repos extend it:
- `claudefana-enterprise` (public) — adds `graph-enrichment-exporter` (Microsoft Graph org data), `jira-tempo-exporter` (Jira/Tempo metrics), expanded 40+ panel dashboard with Organization and Jira correlation rows, K8s manifests
- `claudefana-enterprise-deploy` (private) — org-specific Kustomize overlay, Terraform (Route53, ECR), real secrets, SSO config

Enterprise compose uses Docker Compose `include:` to pull in this core stack.
