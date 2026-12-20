
# Observability guide

How to see what the system is doing: logs, a correlation ID, metrics and one dashboard.
Applies to Staging and Production (Blue-Green, colours `blue` and `green`).

## 1. Logs

Every line is one JSON object with the same field names: `timestamp`, `level`, `message`,
`exception`, `service`, `version`, `environment`, `colour`, `correlationId`, `endpoint`,
`method`, `path`, `statusCode`, `durationMs`. A field an event does not have is left out.

Query the logs of an environment with `scripts/logs.sh`:

```bash
bash scripts/logs.sh staging --since 5m                  # the last 5 minutes
bash scripts/logs.sh staging --status 5xx --since 1h     # only server errors
bash scripts/logs.sh staging --json --since 5m           # raw JSON lines, for copying
bash scripts/logs.sh staging --raw --since 1h | grep -i -E 'password|pwd=|secret|token'   # secret review
```

Find everything one request wrote, by its correlation ID:

```bash
docker logs <container> 2>&1 | python3 scripts/logq.py --id <the id>
```

## 2. Correlation ID

Every response has the header `X-Correlation-ID`, and every log line the request writes
carries the same value in `correlationId`. The `traceId` in an error body is the same id.
A caller may send its own id (8-64 characters: letters, digits, `.`, `_`, `-`); anything else is
replaced by a new one, so a caller cannot write fake lines into our logs.
When a user reports a failure, ask for this id.

## 3. Metrics and the four queries

The application exposes `GET /metrics` (Prometheus format). Prometheus reads each colour
directly on the internal network every 5 seconds. The public port (8081 for Staging) answers
`404` for `/metrics`, so the numbers are not public.

Run these in Prometheus (http://localhost:9090, *Graph*), with the `staging` environment:

| Signal     | Query                                                                                                                                                                                            | Answers                                                                 |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------- |
| Traffic    | `sum by (colour) (rate(http_requests_received_total{environment="staging", endpoint=~"/api.*"}[1m]))`                                                                                          | API requests per second that each colour receives                       |
| Errors     | `sum(rate(http_requests_received_total{environment="staging", endpoint=~"/api.*", code=~"5.."}[1m])) / sum(rate(http_requests_received_total{environment="staging", endpoint=~"/api.*"}[1m]))` | The share of API requests that end in a server error (no data = no 5xx) |
| Latency    | `histogram_quantile(0.95, sum by (le) (rate(http_request_duration_seconds_bucket{environment="staging", endpoint=~"/api.*"}[1m])))`                                                            | The time within which 95 % of requests finish                           |
| Saturation | `sum by (colour) (http_requests_in_progress{environment="staging"})`                                                                                                                           | How many requests are being worked on right now, per colour             |
| Version    | `devopslab_build_info`                                                                                                                                                                         | Always 1; the `version` label says which release each process runs    |

Read p95 and p99, not the average: the average blends the few very slow requests into the
fast ones and shows a number no user experienced.

## 4. Dashboard

Grafana: http://localhost:3000, *Dashboards -> DevOpsLab -> DevOpsLab - Golden Signals*,
environment `staging` or `production`. The dashboard is the file
`observability/grafana/dashboards/golden-signals.json`: change it in a pull request, not only in Grafana.

The **10-second row** (top) answers: is it broken right now (Errors, Latency p95, Traffic),
and which colour and version serve (*Serving now*). During a release it shows two colours for
about a minute; that is expected.

Start the stack with `export GRAFANA_ADMIN_PASSWORD=...` (never in the repository) and
`bash scripts/observability.sh up`; check it with `bash scripts/observability.sh status`.

## 5. What must never be logged

- Passwords, tokens, secrets, connection strings (they contain the database password)
- Whole request objects (`{@Request}`): every field, including future ones, would be written
- SQL parameter values (`EnableSensitiveDataLogging`): that is the data itself
- E-mail addresses, phone numbers, names: log an id instead
- Never use user input as a metric label: every value is a new time series

The secret review of the running system is the last command in section 1.

## 6. Known limit

Metrics are sampled every 5 seconds. A failure that lasts a second or two, on a colour that is
stopped right after, can be missing from the dashboard. The logs keep every request. In the
failed-release drill on Staging (2026-12-19), green's log held 17 responses with status 5xx
within about 2 seconds, while the dashboard showed 0 % errors. When the metrics and the logs
disagree, trust the logs and look for the correlation IDs.
