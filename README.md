# Rivet

**Durable AI workflow execution and GPU-aware inference orchestration.**

Rivet is an open-source project to build a distributed runtime for multi-stage AI workloads. It aims to combine durable DAG execution, worker failure recovery, and resource-aware placement of inference requests—without reimplementing the inference engines themselves.

> **Project status:** Early development. This repository currently contains project documentation; the architecture, APIs, and performance targets below describe the intended implementation, not shipping capabilities or verified results.

## Why Rivet?

An inference server can efficiently generate tokens, but a real application may also need to coordinate dependent jobs, distribute execution across machines, recover from crashes, and decide which GPU worker should serve a model. Rivet focuses on that *orchestration layer*.

## Planned MVP

- **DAG workflows:** Dependency validation, parallel task execution, fan-in/fan-out, cancellation, and result tracking.
- **Durable execution:** PostgreSQL-backed state transitions, event history, checkpoints, and recovery after control-plane restarts.
- **Distributed workers:** Worker registration, capability reporting, heartbeats, leases, bounded retries, and attempt fencing.
- **Inference integration:** Python workers that invoke vLLM for model serving.
- **GPU-aware placement:** VRAM admission checks, model affinity, queue-aware scheduling, and fallback policies.
- **Observability:** Metrics and traces for task dispatch, failures, queue latency, inference throughput, and GPU resources.

Advanced autoscaling, preemption, and custom LLM token-generation/batching are intentionally **out of scope for the first MVP**. vLLM remains responsible for low-level inference and continuous batching.

## Proposed architecture

```text
Client / CLI
     |
     v
Go control plane (API + DAG engine + scheduler)
     |                  |
     |                  +--> PostgreSQL (workflow state, events, leases)
     |
     +---- gRPC dispatch / heartbeats ----+
                                          |
                         +----------------+----------------+
                         |                |                |
                    Python worker    Python worker    Python worker
                         |                |                |
                       vLLM             vLLM         CPU/GPU tasks

           OpenTelemetry -> Prometheus / Grafana
```

### Intended technology stack

| Layer | Choice |
| --- | --- |
| Control plane | Go |
| Inference workers | Python |
| Inference serving | vLLM / PyTorch |
| Service RPC | gRPC + Protocol Buffers |
| Durable state | PostgreSQL |
| GPU telemetry | NVIDIA NVML / DCGM |
| Tracing and metrics | OpenTelemetry, Prometheus, Grafana |
| Local deployment | Docker Compose (Kubernetes later if justified) |

These are design choices for the planned build, not an assertion that these components are already integrated.

## Execution guarantees and tradeoffs

Rivet's intended baseline is **at-least-once task execution** with durable committed state. Workers may finish an external operation and crash before acknowledging it; therefore retries can execute an operation again. Tasks with side effects must use idempotency keys or other deduplication safeguards.

Attempt IDs and fencing tokens will protect committed results from late acknowledgements by expired workers. Event-history reconstruction is **not** a promise of deterministic re-execution of arbitrary user code.

## Success criteria

The MVP should demonstrate:

1. Submission and execution of a multi-stage workflow across multiple workers.
2. Recovery after worker termination or orchestrator restart without losing committed progress.
3. Reproducible tests for concurrent claims, expired leases, retries, and stale acknowledgements.
4. Comparison of round-robin, least-queued, and GPU/model-aware placement using identical workloads.
5. Measurement of Rivet's overhead against direct vLLM inference.

### Proposed benchmark metrics

- **Reliability:** workflow completion, duplicate attempts, recovery time (p50/p95), and state invariants.
- **Scheduling:** dispatch latency, queue wait, placement decisions, model reloads, and rejected tasks.
- **Inference:** time to first token (TTFT), time per output token (TPOT), output tokens/sec, and p50/p95/p99 latency.
- **Resources:** GPU utilization, VRAM headroom, and cold-start duration.

Performance claims will be added **only after repeatable measurements**, with hardware, models, workload profiles, and test methodology published alongside the results.

## Roadmap

1. DAG schema, state machine, API, and local executor
2. PostgreSQL persistence, event history, and restart recovery
3. gRPC workers, leases, fencing, retries, and fault injection
4. Python/vLLM inference integration
5. GPU-aware and model-affinity scheduling
6. Model lifecycle and priority controls
7. Observability, load testing, and benchmark comparisons
8. Hardening, deployment, documentation, and reproducible MVP demo

Track engineering tasks and milestones in the [Rivet Linear project](https://linear.app/ocean-hq/project/rivet-ai-workload-orchestration-engine-7711e22d7ecd).

## Getting started

The public runtime and developer setup are not available yet. As the implementation lands, this section will include prerequisites, local Docker Compose startup, workflow submission examples, and a runnable failure-recovery demo.

## Contributing

Issues, design feedback, benchmark suggestions, and pull requests are welcome. Please discuss substantial architectural changes in an issue before investing in a large implementation.

Priorities for contributions are correctness under failure, testability, measurable performance, and small, reviewable changes.

## License

MIT License. See [LICENSE](LICENSE).

Copyright (c) 2026 Shashwat Dixit.
