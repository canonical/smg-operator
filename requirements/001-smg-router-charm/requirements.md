# Requirements: Shepherd Model Gateway charm

## Why

A model served by several OpenAI-compatible model servers, one per GPU or per node, keeps a separate prompt cache on each server. A request that reaches a server without its prompt prefix in cache is computed again from the first token, which for long agent conversations costs seconds of prefill per turn. Shuffle and least-busy routing send about half of the follow-up turns to the wrong server when there are two. The Shepherd Model Gateway (SMG) routes each request to the server most likely to hold its prefix, without the client sending a session identifier. Operators need it deployed and configured by Juju on Kubernetes, with its routing decisions, worker health and latency visible in the Canonical Observability Stack (COS), so they can tell whether cache-aware routing is working and which server is saturated.

## Stories

- **US-1 (P1)**: An operator running several model servers that serve the same model needs one OpenAI-compatible endpoint that sends each request to the server most likely to hold its prompt prefix, so that conversations are not computed again on another server and clients need no session header. Motivates FR-001, FR-002, FR-003, FR-004, FR-005, FR-006, FR-007.
- **US-2 (P1)**: An operator needs to change the model servers and the routing settings without redeploying, so that a server can be added, replaced or drained in place. Motivates FR-008, FR-009, FR-010, FR-011.
- **US-3 (P1)**: An operator needs the router's request rate, latency, errors, routing decisions and per-server health and load in COS, with alerts for failing servers, so that they can see whether cache-aware routing works and act before clients notice. Motivates FR-016, FR-017, FR-018, FR-019, FR-020.
- **US-4 (P2)**: An operator needs the API protected by a key kept in a Juju secret and the router's control plane unreachable from outside the pod, so that only intended clients send requests and no client can change the server list. Motivates FR-012, FR-013, FR-014, FR-015.
- **US-5 (P1)**: A contributor needs the integration tests to run in a disposable LXD virtual machine and in CI against two stand-in model servers that report which one answered, so that routing, streaming and errors are proven end to end. Motivates FR-021, FR-022.

## Requirements

- **FR-001**: THE SYSTEM SHALL run the SMG router in Kubernetes, managed by Juju, from the upstream SMG container image.
- **FR-002**: THE SYSTEM SHALL route to the model servers, called workers, whose addresses the operator lists in config, and SHALL validate each address as an `http` or `https` URL.
- **FR-003**: THE SYSTEM SHALL serve the OpenAI-compatible API, including model listing and streaming and non-streaming chat completions, on a Kubernetes service in the model.
- **FR-004**: THE SYSTEM SHALL use the cache-aware routing policy by default, and SHALL let the operator choose another policy that SMG supports for HTTP workers.
- **FR-005**: THE SYSTEM SHALL expose these cache-aware routing settings as named config options, with defaults that keep a growing conversation on one worker and spread new conversations across workers:
  - the minimum share of a request's prefix that must match a worker's cached prefixes before the request is sent to that worker
  - the absolute and relative load difference between workers above which requests are balanced regardless of cache
  - how long a routed prefix stays associated with a worker
- **FR-006**: WHILE no worker is configured, THE SYSTEM SHALL report a waiting status and serve no requests.
- **FR-007**: WHILE fewer workers are healthy than are configured, THE SYSTEM SHALL report in the unit status how many of the configured workers are healthy, and SHALL keep routing to the healthy ones.
- **FR-008**: WHEN only the worker list changes, THE SYSTEM SHALL add and remove workers in the running router without restarting it, so that the routing state for the remaining workers is kept.
- **FR-009**: WHEN any other setting or the secret changes, THE SYSTEM SHALL apply the change without a manual restart.
- **FR-010**: THE SYSTEM SHALL accept additional SMG command-line options in a passthrough config option, and SHALL refuse with a blocked status naming the option any option that the charm manages: addresses and ports, workers, API keys, metrics, logging destination, the control plane and the mesh.
- **FR-011**: IF the config is invalid THEN THE SYSTEM SHALL report a blocked status that names the invalid option, and SHALL keep the router running with the last valid configuration.
- **FR-012**: WHERE the operator names a Juju secret with an API key in config, THE SYSTEM SHALL require that key on the serving routes.
- **FR-013**: THE SYSTEM SHALL pass the API key to the workload only in its environment or in a file readable by the workload user, and SHALL NOT write it to config, the Pebble plan, status, logs or relation data.
- **FR-014**: THE SYSTEM SHALL serve SMG's control plane, including the worker registry, only on the pod's loopback interface.
- **FR-015**: THE SYSTEM SHALL serve the liveness and readiness probes on a port of their own, so that probes are not delayed by request traffic.
- **FR-016**: WHEN related to Prometheus through the `metrics-endpoint` relation, THE SYSTEM SHALL offer a scrape job for the router's metrics on every unit.
- **FR-017**: WHEN related to Grafana through the `grafana-dashboard` relation, THE SYSTEM SHALL provide a dashboard that shows, per worker where the metric has a worker label:
  - request rate, error rate and request duration percentiles per route
  - the share of requests the cache-aware policy routed by prefix match and the share it balanced by load, and the distribution of prefix match ratios
  - requests sent to each worker, and each worker's health, circuit breaker state, retries and in-flight requests
  - the number of connections and requests waiting for admission
- **FR-018**: WHEN related to Prometheus, THE SYSTEM SHALL provide alert rules that fire when the scrape target is down, when no worker is healthy, when a worker stays unhealthy or its circuit breaker stays open for 5 minutes, and when more than 5% of requests fail over 10 minutes.
- **FR-019**: WHEN related to Loki through the `logging` relation, THE SYSTEM SHALL forward the router's logs.
- **FR-020**: THE SYSTEM SHALL NOT include prompt or completion content in its logs or metric labels with the default configuration.
- **FR-021**: THE SYSTEM SHALL have integration tests that deploy the charm on a real Kubernetes model with two stand-in workers that identify themselves in each response, and check routing, streaming, the API key, worker changes and the COS relations.
- **FR-022**: WHERE the address of a real local model server is given to the integration tests, THE SYSTEM SHALL run the request tests against it as a worker.
- **FR-023**: WHILE more than one unit is planned, THE SYSTEM SHALL report a blocked status on every unit other than the leader, and those units SHALL serve no requests.

## Key Entities

- **Worker**: an OpenAI-compatible model server the router sends requests to, named by its URL.
- **Routing policy**: how the router picks a worker for a request. The cache-aware policy keeps a tree of the prompt prefixes it has sent to each worker.
- **Credentials secret**: a Juju secret holding the API key under the key `api-key`.

## Success Criteria

- **SC-001**: An operator goes from an empty model to an endpoint that answers a chat completion through two workers with at most 3 Juju commands, in under 10 minutes on a prepared controller.
- **SC-002**: With two workers and 8 conversations of 6 turns sent without a session header, at least 95% of the turns after the first reach the worker that answered the conversation's first turn.
- **SC-003**: In the same test, each worker answers the first turn of between 3 and 5 of the 8 conversations.
- **SC-004**: With 8 conversations that share a system prompt of at least 20,000 characters and differ after it, each worker answers the first turn of between 3 and 5 of them.
- **SC-005**: A change to the worker list is in effect within 30 seconds of `juju config` returning, with 0 failed requests to the workers that remain, and the router process is not restarted.
- **SC-006**: Any other configuration change is in effect within 60 seconds of `juju config` returning.
- **SC-007**: Routing adds less than 20 ms to the median time to first token compared with calling a worker directly, measured from the same VM.
- **SC-008**: 100% of chat completion requests without the API key are refused while a key is set.
- **SC-009**: 0 occurrences of the API key in `juju config`, `juju status`, the Pebble plan and the workload and charm logs during the integration tests.
- **SC-010**: Within 5 minutes of relating the charm to COS and sending requests, Prometheus holds the router's request, routing decision and worker health series, and every panel of the dashboard shows data.
- **SC-011**: Stopping one of two workers makes the worker-unhealthy alert fire within 7 minutes and leaves 100% of new requests answered by the other worker within 60 seconds.
- **SC-012**: A unit settles to active within 5 minutes of deployment on a prepared controller.
- **SC-013**: Every release has a charm revision for amd64 and for arm64, and the integration tests pass on both.

## Edge Cases

- A worker that is unreachable when it is added is registered and reported unhealthy. The router routes to it once its health checks pass.
- Workers that serve different models are allowed. The router sends each request only to workers that serve the requested model.
- A request for a model no worker serves fails with a model-not-found error, and the router stays up.
- A restart of the router, for a setting other than the worker list or for a refresh, empties the prefix tree. Conversations then start new cache entries on whichever worker the policy picks.
- Without the API key set, the serving routes accept every request. The health routes and model listing answer without a key in either case.
- SMG forwards the API key to a worker that has no key of its own. A worker that rejects unknown keys must accept it or need none.
- A passthrough option that SMG does not recognize, or a value it refuses, is reported in a blocked status naming the option, and the last valid configuration keeps running.
- A removed worker drains: requests already sent to it finish, and no new request is sent to it.

## Assumptions

- The workers speak the OpenAI-compatible HTTP API and answer `GET /v1/models`. SMG registers a worker it cannot identify as a generic OpenAI-compatible worker.
- The upstream image is `lightseekorg/smg`, published for amd64 and arm64, and runs as a non-root user.
- SMG reports routing, worker and request metrics in Prometheus format on a port of its own. It does not report token counts or the workers' cache hits: those come from the client in front, such as LiteLLM, and from the model servers.
- SMG answers its liveness and readiness probes without an API key.
- SMG adds and removes workers through its control plane while it runs, and drains a removed worker.
- The workers' own availability is the concern of whatever runs them.
- CI has no local model server, so CI runs the integration tests against stand-in workers.

## Out of Scope

- More than one serving unit. SMG's mesh shares routing state between routers, and needs a peer relation that publishes each unit's pod IP, because mesh peers are refused by hostname.
- A relation that gives the LiteLLM charm the router's address. Until one exists, LiteLLM's model entries point at the router's service address.
- Ingress. Clients in the same Kubernetes cluster use the service address.
- Discovering workers from Kubernetes labels, gRPC workers, and prefill-decode disaggregation.
- TLS on the serving routes.
