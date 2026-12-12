# Preface

What the charm deploys, how one reconcile turns Juju state into the SMG workload, and which module implements each concern. Read this before changing anything under `src/` or `charmcraft.yaml`.

IMPORTANT: Read the `.kb/agents.md` file.


# Laws

## §1 - Holistic reconcile

Every state-changing event runs the one `_reconcile` handler in `src/charm.py`, which derives the whole desired state and applies it. Do not add an event handler that changes the workload partially.

## §2 - Pure configuration

`src/smg_config.py` turns config options and secret content into the router's command line, its environment and the worker list, without touching the Juju model or the container. Keep it pure so it is unit tested without `ops`.

## §3 - Status from collect-status

Unit status is set only in the collect-status handler. A reconcile that cannot proceed raises an error carrying the status and leaves the message for collect-status to report.

## §4 - Key only in the environment

The API key reaches the workload as the `SMG_API_KEY` environment variable of the Pebble service, never as a command-line option, because the command line is visible in the Pebble plan. Never write the key into a status message, a log line or relation data.

## §5 - Workers through the control plane

A change that touches only the worker list is applied through SMG's control plane on the pod's loopback interface: `POST /workers` for an added URL and `DELETE /workers/<id>` for a removed one. The router is not restarted for it, so the prefix tree for the remaining workers is kept. The command line still lists the full worker set, so a later restart starts with the same workers.

## §6 - Last valid configuration keeps running

A configuration is checked before it replaces the running one, including the passthrough options, which are parsed with SMG's own argument parser in the workload container. An invalid configuration blocks the unit and changes nothing in the workload.

## §7 - Control plane on loopback

The admin listener, which serves the control plane and the worker registry, binds to `127.0.0.1`. The serving port never serves control-plane routes.

## §8 - One serving unit

SMG keeps its prefix tree in memory per process. Only the leader runs the router. Other units block, stop the router and keep a Pebble check at the `ready` level failing, so that Juju's readiness probe keeps their pods out of the Service and it never spreads one conversation across routers with different trees. Pebble counts a container with no checks as healthy, so the check exists from the first hook that reaches Pebble. Routers that share state need SMG's mesh (Out of Scope in the requirements).

## §9 - Upstream image

The workload is the upstream `lightseekorg/smg` image, pinned by version tag in `upstream-source` in `charmcraft.yaml`. `src/defaults.py` mirrors its entrypoint, user and ports. Update both together when the image changes them, and re-check the facts under Workload below.

## §10 - Observability assets in the source tree

The Grafana dashboard is `src/grafana_dashboards/smg.json` and the alert rules are under `src/prometheus_alert_rules/`. A change to a metric name the dashboard or a rule uses updates both in the same pull request, checked against the metrics the pinned image reports.


# Concepts

## Modules

- `src/charm.py`: the `CharmBase` subclass. Event wiring, `_reconcile`, worker reconciliation through the control plane, and status.
- `src/smg_config.py`: options and secret content to the command line, the environment and the worker list, with validation.
- `src/workload.py`: the Pebble layer. One service, `smg`, with liveness and readiness checks on the health port.
- `src/defaults.py`: ports, paths, user, service, check, relation and secret key names.
- `lib/charms/`: vendored `prometheus_k8s.v0.prometheus_scrape`, `grafana_k8s.v0.grafana_dashboard` and `loki_k8s.v1.loki_push_api`. Update them with `charmcraft fetch-libs`, never by hand.

## Ports

| Port | Bind | Serves |
|---|---|---|
| 30000 | all interfaces | The OpenAI-compatible API, model listing and the health routes. |
| 30001 | all interfaces | `/liveness`, `/readiness` and `/health` only, for Pebble checks. |
| 30002 | `127.0.0.1` | The control plane: `/workers` and the admin routes. |
| 29000 | all interfaces | Prometheus metrics. |

## Workload

These facts were checked against `lightseekorg/smg:1.15.0`.

- The entrypoint is `python3 -m smg.launch_router`. Options are passed directly, without a `launch` subcommand.
- The image runs as user `smg` (UID 65532, GID 999).
- With `--admin-port` set, `/workers` answers 404 on the serving port. With an API key set, the control plane requires it.
- `SMG_API_KEY` sets the API key. Chat completions without it answer 401. `/v1/models`, `/health`, `/liveness` and `/readiness` answer without it.
- `POST /workers` with `{"url": ...}` queues the addition and answers with the new worker's ID. `DELETE /workers/<id>` puts the worker in `draining`. `GET /workers` lists each worker's URL, status and health.
- An option the parser does not recognize stops the process with `unrecognized arguments` before it binds a port.
- A worker that answers `/v1/models` but is not vLLM or SGLang is registered as a generic OpenAI-compatible worker, with a warning.
- The metrics include `smg_router_requests_total`, `smg_router_request_errors_total`, `smg_http_request_duration_seconds`, `smg_worker_selection_total`, `smg_cache_aware_policy_branch_total` (branches `tree_match` and `expected_wait_fallback`), `smg_cache_aware_match_ratio`, `smg_worker_requests_total`, `smg_worker_health`, `smg_worker_cb_state`, `smg_worker_retries_total`, `smg_admission_inflight` and `smg_http_connections_active`. Per-worker series carry a `worker` label with the worker's URL. None counts tokens.
