# Hey, I'm Aditya 👋

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&duration=2500&pause=800&color=2563EB&center=true&vCenter=true&width=600&lines=Cloud+Native+%26+Go+Systems+Engineer;Upstream+Prometheus+%26+Thanos+Contributor;L4+Proxies+%7C+Concurrency+%7C+Observability;Zero-Allocation+Go+Performance" alt="Typing SVG" />
</p>

<p align="center">
  <a href="https://primefold-portfolio.vercel.app/">
    <img src="https://img.shields.io/badge/Portfolio-Visit-2563EB?style=flat&logo=vercel&logoColor=white" alt="Portfolio" />
  </a>
  <a href="https://github.com/PrimeFold?tab=repositories">
    <img src="https://img.shields.io/badge/Projects-Browse-2563EB?style=flat&logo=github" alt="Projects" />
  </a>
  <a href="https://www.linkedin.com/in/aditya-raj-primefold">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat&logo=linkedin" alt="LinkedIn" />
  </a>
</p>

---

## 🧑‍💻 About Me

I am a systems and backend engineer focused on **high-throughput, cloud-native infrastructure in Go**. I operate at the intersection of network sockets, zero-allocation memory pooling (`sync.Pool`), cache-line contention, and high-concurrency runtime primitives.

- Upstream contributor to **Prometheus**, **Thanos**, and **OpenCost**.
- Building benchmarked, low-latency data plane components (L4 reverse proxies, lock-striped rate limiters, concurrent storage engines).
- Relentless focus on correctness: race verification (`go test -race`), heap profiling (`pprof`), and table-driven test suites.

---

## 🌐 Upstream Cloud-Native Contributions (CNCF)

| Project | Organization | PR / Impact | Status | Tech |
|---|---|---|---|---|
| [**Prometheus Core**](https://github.com/prometheus/prometheus) | CNCF / Graduated | [#20256](https://github.com/prometheus/prometheus/pull/20256) · Comprehensive test coverage across `model/labels` (label validation, hashing, `StringNoSpace` sanitization). Reviewed by Bartek Płotka. | **Merged** | Go, Metrics, CI |
| [**Thanos**](https://github.com/thanos-io/thanos) | CNCF / Graduated | [#9136](https://github.com/thanos-io/thanos/pull/9136) · Resolved native histogram counter reset losses across replica switches in `pkg/dedup/iter.go` (+91.1% pkg coverage). | **In Review** | Go, PromQL, Dedup |
| [**OpenCost**](https://github.com/opencost/opencost) | CNCF / Sandbox | [#4144](https://github.com/opencost/opencost/pull/4144) · Lifecycle unit tests for `ConfigMapWatchers.Stop()`, achieving 100% method coverage (+14.3% pkg jump). | **Open** | Go, Concurrency |
| [**OpenCost**](https://github.com/opencost/opencost) | CNCF / Sandbox | [#4146](https://github.com/opencost/opencost/pull/4146) · Dead code elimination in `ParseAggregationProperties` & Prometheus sanitization tests. | **Open** | Go, Prometheus |
| [**Jaeger Tracing**](https://github.com/jaegertracing/jaeger) | CNCF / Graduated | [#9956](https://github.com/jaegertracing/jaeger/pull/9956) · Unit test suites for runtime build metrics. | **Open** | Go, Distributed Tracing |

---

## ⚡ Featured Systems Projects

### 🔹 [PortPulse](https://github.com/PrimeFold/portpulse) · High-Performance Cloud-Native API Gateway
A production-grade API gateway and Layer-4 reverse proxy engineered for minimal overhead under heavy connection loads.
- **Lock-Striped Rate Limiter:** 32-shard partitioned concurrency model benchmarked at **~7.95M ops/s**, completely eliminating global mutex contention.
- **Observability & Draining:** Integrated gRPC distributed tracing context propagation and clean graceful socket draining on termination.
- **Stack:** Go · L4 Proxy · Lock Striping · gRPC · Distributed Tracing · Benchmarks

### 🔹 [GoBalance](https://github.com/PrimeFold/gobalance) · Zero-Allocation L4 TCP Reverse Proxy
A high-throughput Layer 4 TCP load balancer written in Go with least-connections routing, dynamic health-check daemon, and live Prometheus metric exposition.
- **Zero-Allocation Data Plane:** Benchmarked at **26 ns/op** with **0 heap allocations/op** using a global 32KB `sync.Pool` buffer recycling pipeline.
- **Reliability:** Built with atomic counters, `net/http/pprof` runtime profiling, and graceful socket connection draining.
- **Stack:** Go · TCP Sockets · sync.Pool · Prometheus · pprof · Benchmarks

### 🔹 [ByteCache](https://github.com/PrimeFold/bytecache) · Concurrent In-Memory Key-Value Store
An in-memory key-value database running over raw TCP sockets with active background TTL expiration.
- **Throughput:** Clocking **50M+ reads/sec (20.4 ns/op)** and **31M+ writes/sec (31.8 ns/op)** under `-race` verification with zero heap allocations on hot paths.
- **Concurrency:** Thread-safe read/write locking via sharded `sync.RWMutex`, active background eviction daemon preventing memory leaks.
- **Stack:** Go · Raw TCP Protocol · sync.RWMutex · Cobra CLI · Benchmarks

### 🔹 [PulseGuard](https://github.com/PrimeFold/pulseguard) · Autonomous SRE Incident Response Platform
A multi-tenant production console that ingests raw production logs, aggregates errors using SHA-256 signatures and sliding-window rate-limiting, and utilizes an AI agent with RAG (pgvector) to draft hotfixes.
- **Stack:** Go / Next.js · Redis · PostgreSQL + pgvector · Prisma · Docker

---

## 🛠️ Technical Competence

- **Languages:** Go (Runtime internals, Goroutines, Channels, Atomics, Memory Pooling), TypeScript, SQL, Bash
- **Systems & Networking:** Layer-4 TCP Sockets, gRPC (HTTP/2), Reverse Proxies, Wire Protocols, Lock Striping, Cache Contention Mitigation
- **Cloud-Native & Observability:** Prometheus (client_golang, PromQL, metric exposition), OpenTelemetry, Jaeger, Thanos, Kubernetes (k8s.io/api, client-go)
- **Diagnostics & Profiling:** `pprof` (CPU/Heap/Block), `go test -race`, Benchmark Suites (`testing.B`), Linux systems programming, Docker

---

## 🚧 Active Engineering Focus

- Deepening low-level Go runtime internals, lockless data structures, and ring-buffer metric aggregation pipelines.
- Upstream contributions across the CNCF observability ecosystem (Prometheus, Thanos, OpenTelemetry).
- Targeting Tier-1 CNCF LFX Mentorships & GSoC 2027 in cloud-native systems.

---

## 🤝 Let's Connect

<p align="left">
  <a href="https://primefold-portfolio.vercel.app/">
    <img src="https://img.shields.io/badge/Portfolio-2563EB?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" />
  </a>
  <a href="https://www.linkedin.com/in/aditya-raj-primefold">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://x.com/aditya_xb26476">
    <img src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white" alt="X" />
  </a>
  <a href="mailto:cyberadi336@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=2563EB&height=100&section=footer" alt="" />
</p>
