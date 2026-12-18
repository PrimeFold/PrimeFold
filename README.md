# Hey, I'm Aditya 👋

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&duration=2500&pause=800&color=2563EB&center=true&vCenter=true&width=640&lines=Go+Systems+%26+Cloud-Native+Engineer;Upstream+Prometheus+%26+CNCF+Contributor;Kubernetes+Operators+(controller-runtime+%26+client-go);Zero-Allocation+Data+Planes+%26+WAL+Storage" alt="Typing SVG" />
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

Go systems and cloud-native infrastructure engineer building at the intersection of **networked data planes, crash-resilient storage, and Kubernetes control planes**.

- **Upstream Go Contributor:** Merged PRs in **Prometheus Core**, **Gigapipe**, and **Keploy**; active core PRs in review with Prometheus maintainers (`@bwplotka`, `@bboreham`, `@jamesconwaydev`).
- **Kubernetes & Observability:** Building production-style Kubernetes Operators (`controller-runtime`, `client-go`, `cert-manager` webhooks, `envtest`) and `EndpointSlice`-driven L4 proxies.
- **Systems Discipline:** Standard-library-first Go (`net`, `sync`, `sync/atomic`, `hash/crc32`), `-race` verification, and zero-allocation benchmarking (`testing.B`, `pprof`).

---

## 🌐 Upstream Open Source Contributions

| Project | PR / Impact | Status | Area |
|---|---|---|---|
| [**Prometheus Core**](https://github.com/prometheus/prometheus) | [#20256](https://github.com/prometheus/prometheus/pull/20256) · Unit test coverage for `StringNoSpace`, hashing, and matcher helpers in `model/labels` (+236/-12). | **Merged** | Go, `model/labels` |
| [**Gigapipe**](https://github.com/metrico/gigapipe) | [#1140](https://github.com/metrico/gigapipe/pull/1140) · Fixed Tempo v2 tag values endpoint returning tag names when `q` is omitted + integration test (`Fixes #1131`). | **Merged** | Go, TraceQL |
| [**Keploy**](https://github.com/keploy/keploy) | [#5260](https://github.com/keploy/keploy/pull/5260) · Prevented nil/empty slice panic in Postman form-data file importer with regression tests (`Fixes #4630`). | **Merged** | Go, Testing |
| [**Prometheus Core**](https://github.com/prometheus/prometheus) | [#20560](https://github.com/prometheus/prometheus/pull/20560) · Fixed `stringlabels` `1<<24` off-by-one (`16777215`-byte ceiling) and set `1MB` default `label_value_length_limit`. Approved by `@bboreham`. | **Approved / In Review** | Go, `config`, `labels` |
| [**Prometheus Core**](https://github.com/prometheus/prometheus) | [#20454](https://github.com/prometheus/prometheus/pull/20454) · Enforced lexicographical label-sorting validation across Remote Write 1.0/2.0 (`storage/remote`, `writev2`). | **In Review** | Go, Remote Write |
| [**Polar Signals FrostDB**](https://github.com/polarsignals/frostdb) | [#1015](https://github.com/polarsignals/frostdb/pull/1015) · Enforced two-stage aggregation in `physicalplan` independent of `GOMAXPROCS` (`Fixes #769`). | **Open** | Go, Columnar Engine |
| [**Thanos**](https://github.com/thanos-io/thanos) & [**Coroot**](https://github.com/coroot/coroot) | [thanos#9136](https://github.com/thanos-io/thanos/pull/9136) (native histogram dedup) · [coroot#1122](https://github.com/coroot/coroot/pull/1122) (`machine_id` node correlation). | **Open** | Go, Observability |

---

## ⚡ Featured Systems & Kubernetes Projects

### 🔹 [portpulse-operator](https://github.com/PrimeFold/portpulse-operator) · Kubernetes Operator (`controller-runtime` & Kubebuilder)
Declarative Kubernetes Operator managing [`portpulse`](https://github.com/PrimeFold/portpulse) edge API gateway deployments via `PortPulseGateway` CRDs (`gateway.primefold.dev/v1alpha1`).
- **Control Plane & Webhooks:** Reconciles `Deployment` and `Service` resources (`ctrl.CreateOrUpdate`, `OwnerReferences`, `GenerationChangedPredicate`, Finalizers, K8s Events) with live `cert-manager` mTLS Defaulting/Validating Admission Webhooks.
- **Observability & Verification:** Exposes custom Prometheus metrics (`portpulse_operator_ready_replicas`, `reconciles_total`) and passes `envtest` on Kubernetes 1.37 (**75.5%** controller / **93.9%** webhook coverage).

### 🔹 [k8s-watch](https://github.com/PrimeFold/k8s-watch) · Kubernetes-Native L4 TCP Load Balancer
In-cluster Layer-4 TCP reverse proxy built directly on `client-go` `EndpointSlice` `SharedInformer`s and least-privilege RBAC.
- **Lock-Free Routing:** Swaps ready Pod IPs via `atomic.Pointer[[]string]` and routes round-robin with `atomic.Uint64` at **17.86 ns/op, 0 allocs/op** (`BenchmarkPickBackend-18`), paired with 32KB `sync.Pool` socket buffering (`-race` clean).

### 🔹 [wal-kv](https://github.com/PrimeFold/wal-kv) · Crash-Resilient WAL Key-Value Engine
Minimalist in-memory KV storage engine in pure Go stdlib backed by an append-only Write-Ahead Log.
- **Durability & Concurrency:** Binary framing with IEEE CRC32 checksums, automatic torn-write tail truncation on crash recovery, tombstone deletions, and a deadlock-free unidirectional `writeMu -> dbMu` lock hierarchy.

### 🔹 [gobalance](https://github.com/PrimeFold/gobalance) · Zero-Allocation L4 TCP Reverse Proxy
Concurrent Layer-4 TCP load balancer with least-connections routing, active TCP health probing, and Prometheus telemetry.
- **Performance:** **26 ns/op, 0 allocs/op** on the 32KB `sync.Pool` buffer path, sustaining **22,000+ req/s**.

### 🔹 [bytecache](https://github.com/PrimeFold/bytecache) · Sharded In-Memory TCP Key-Value Store
Raw TCP in-memory KV store with active background TTL eviction and Cobra CLI.
- **Concurrency:** 32-shard `sync.RWMutex` lock striping reaching **50M+ ops/sec** (`go test -race` clean).

---

## 🛠️ Technical Stack

- **Languages:** Go (primary), C++, TypeScript, SQL
- **Go Systems & Concurrency:** Go stdlib (`net`, `sync`, `sync/atomic`, `io`, `bytes`, `hash/crc32`), `sync.Pool`, Lock Striping, WAL Durability, gRPC/Protobuf v3, `-race` testing, `testing.B`, `pprof`
- **Cloud-Native & Kubernetes:** Kubernetes (`controller-runtime`, `client-go`, Kubebuilder, CRDs, Admission Webhooks, RBAC, `envtest`), Prometheus (Remote Write, `model/labels`), Thanos, Docker, Linux

---

## 🚧 Current Focus

- Landing upstream Prometheus Core PRs (`#20454`, `#20560`) and targeting **LFX Mentorship Spring 2027** & **GSoC 2027 (CNCF)**.
- Open to remote Go systems / Kubernetes backend roles and scoped contract sprints.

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
