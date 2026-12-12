# Shepherd Model Gateway Operator

## Description

The Shepherd Model Gateway Operator deploys and operates the [Shepherd Model Gateway](https://github.com/smg-project/smg) (SMG), a router that sends each OpenAI-compatible request to the model server most likely to hold its prompt prefix in cache, on Kubernetes. A model served by several servers, one per GPU or per node, keeps a separate prompt cache on each. The router keeps a growing conversation on the server that already holds it and spreads new conversations across servers, without the client sending a session identifier.

The operator provides:

- cache-aware routing to a list of OpenAI-compatible model servers, with the routing policy and its thresholds as config options
- changes to the server list applied to the running router, without losing its routing state
- an API key kept in a Juju secret, and the router's control plane reachable only from inside the pod
- metrics, a Grafana dashboard, alert rules and log forwarding for the Canonical Observability Stack (COS)

The charm runs the upstream `lightseekorg/smg` image on amd64 and arm64. The behavior the charm commits to is defined in [`requirements/`](requirements/).

## Usage

Bootstrap a Kubernetes controller to Juju (Juju 3.6+) and create a model:

```shell
juju add-model smg
```

### Workers

SMG calls the model servers it routes to workers. List their addresses in `worker-urls`, separated by spaces. Each worker must answer `GET /v1/models`:

```shell
juju deploy shepherd-model-gateway --channel edge \
  --config worker-urls="http://10.0.0.5:8081 http://10.0.0.5:8082"
```

Clients call port 30000 of the `shepherd-model-gateway` service:

```shell
curl http://shepherd-model-gateway.<model>.svc.cluster.local:30000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model": "<a model the workers serve>", "messages": [{"role": "user", "content": "Hello"}]}'
```

The unit waits until at least one worker is configured, and its status says how many of the configured workers are healthy. The router sends a request only to healthy workers that serve the requested model.

A change to `worker-urls` is applied to the running router: added workers start receiving requests once their health checks pass, and removed workers finish the requests they hold and receive no new ones. The routing state for the other workers is kept. Any other change restarts the router, which empties its routing state.

### Routing

The default policy, `cache_aware`, keeps a tree of the prompt prefixes it has sent to each worker. A request goes to the worker holding the longest matching prefix when the match covers at least `cache-threshold` of the request, unless that worker is overloaded. Other requests go to the least loaded worker.

| Option | Default | SMG's default | Effect |
|---|---|---|---|
| `policy` | `cache_aware` | `cache_aware` | Routing policy: `cache_aware`, `round_robin`, `random`, `power_of_two`, `least_load`, `consistent_hashing` or `prefix_hash`. |
| `cache-threshold` | `0.9` | `0.3` | Share of a request's prefix that must match a worker's prefixes for the request to follow it. |
| `balance-abs-threshold` | `2` | `64` | Requests in flight above the mean before a matched worker is skipped for the least loaded one. |
| `balance-rel-threshold` | `1.25` | `1.5` | The ratio to the mean that must also be exceeded before a matched worker is skipped. |
| `cache-ttl` | `3600` | `180` | Seconds a routed prefix stays associated with a worker. |

The charm's defaults suit a few workers serving long conversations. A high `cache-threshold` keeps a follow-up turn, whose prefix is almost the whole request, on its worker, while new conversations that share only a system prompt are balanced. Low balance thresholds act on the small differences in load that a pool of two to eight workers has. `cache-ttl` should approximate how long the workers keep a prefix in cache.

### Options

| Option | Default | Effect |
|---|---|---|
| `request-timeout` | SMG's | Seconds before a request to a worker fails, at least 1. |
| `log-level` | `info` | `debug`, `info`, `warn` or `error`. |
| `extra-args` | | Further SMG command-line options, such as `--retry-max-retries 2`. |

Options the charm manages are refused in `extra-args` with a blocked status naming the option: the addresses and ports, the workers, the API key, metrics, the log destination, the control plane and the mesh. An option SMG does not recognize is refused the same way. In both cases the last valid configuration keeps running.

### API key

Store a key in a secret to require it on the serving routes:

```shell
juju add-secret smg-credentials api-key=<random>
juju grant-secret smg-credentials shepherd-model-gateway
juju config shepherd-model-gateway credentials-secret=<secret URI>
```

Clients then send `Authorization: Bearer <random>`. SMG also sends the key to every worker, so a worker that checks keys must accept it.

### One unit

The charm serves from one unit. With more than one unit, every unit other than the leader blocks and serves no requests. Routers that share routing state need SMG's mesh, which a later feature adds.

### LiteLLM in front

The router serves the workers' model names. To use it behind the [LiteLLM charm](https://github.com/canonical/litellm-operator), point a LiteLLM model entry at the router's service:

```shell
juju config litellm models='
- name: local
  model: openai/<a model the workers serve>
  api-base: http://shepherd-model-gateway.<model>.svc.cluster.local:30000/v1
'
```

LiteLLM keeps its virtual keys, budgets and spend tracking, and SMG picks the worker. LiteLLM's own routing and session affinity are then unused, because LiteLLM sees one upstream.

## Relations / Integrations

- `metrics-endpoint`: Prometheus (`prometheus-k8s`) scrapes the router's metrics and loads its alert rules. Optional.
- `grafana-dashboard`: Grafana (`grafana-k8s`) loads the router's dashboard. Optional.
- `logging`: Loki (`loki-k8s`) receives the router's logs. Optional.

With COS Lite deployed in another model and its offers consumed:

```shell
juju integrate shepherd-model-gateway prometheus
juju integrate shepherd-model-gateway grafana
juju integrate shepherd-model-gateway loki
```

## Observability

The dashboard shows, per worker where SMG reports one:

- request rate, error rate and request duration percentiles per route
- how the cache-aware policy decided: the share of requests routed by prefix match and the share balanced by load, and the distribution of prefix match ratios
- requests sent to each worker, its health, circuit breaker state, retries and requests in flight
- open connections and requests waiting for admission

The alert rules fire when the scrape target is down, when no worker is healthy, when a worker stays unhealthy or its circuit breaker stays open for 5 minutes, and when more than 5% of requests fail over 10 minutes.

SMG does not count tokens or see the workers' caches. Token throughput, time to first token and cached tokens per request come from the client in front, such as LiteLLM, and the workers' cache hits from the model servers' own metrics. Model servers outside Kubernetes can be scraped through the `prometheus-scrape-target-k8s` charm.

## Security

- The API key reaches the workload only through its environment. It never appears in `juju config`, the Pebble plan, status, logs or relation data.
- Without `credentials-secret`, the serving routes accept every request. Model listing and the health routes `/health`, `/liveness` and `/readiness` answer without a key in either case.
- The control plane, which adds and removes workers, listens only on the pod's loopback interface.
- Prompts and completions are not logged.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for how features are defined, built and tested.

## License

Copyright 2026 Canonical Ltd. The Shepherd Model Gateway Operator is free software, distributed under the Apache Software License, version 2.0. See [LICENSE](LICENSE) for more information. SMG itself is licensed under the Apache License, version 2.0, by the SMG Team.
