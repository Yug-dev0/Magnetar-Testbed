<div align="center">

<h1>⚡ MAGNETAR ⚡</h1>

<p><em><strong>Adaptive Edge Load Balancer • Thompson Sampling MAB • Real-Time Kafka Telemetry</strong></em></p>

<a href="https://github.com/Yug-dev0">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&duration=2800&pause=900&color=A855F7&center=true&vCenter=true&width=720&lines=SMART+EDGE+ROUTING+POWERED+BY+THOMPSON+SAMPLING;CLOUDFLARE+WORKERS+%2B+GO+LEARNER+%2B+APACHE+KAFKA;SHIFTING+TRAFFIC+AWAY+FROM+DEGRADED+NODES+IN+REAL+TIME;INTERACTIVE+NEXT.JS+STRESS-TEST+%26+TELEMETRY+WORKBENCH" alt="Magnetar Typing Banner" />
</a>

<br /><br />

<img src="./docs/images/magnetar-hero.jpg" alt="Magnetar — Adaptive Edge Load Balancer Hero Banner" width="100%" />

<br /><br />

<p>
  <img src="https://img.shields.io/badge/Cloudflare_Workers-F38020?style=for-the-badge&logo=cloudflareworkers&logoColor=white" alt="Cloudflare Workers" />
  <img src="https://img.shields.io/badge/Hono-E36002?style=for-the-badge&logo=hono&logoColor=white" alt="Hono" />
  <img src="https://img.shields.io/badge/Go_1.25-00ADD8?style=for-the-badge&logo=go&logoColor=white" alt="Go 1.25" />
  <img src="https://img.shields.io/badge/Apache_Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white" alt="Apache Kafka" />
  <img src="https://img.shields.io/badge/Next.js_16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js 16" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Upstash_Redis-00E9A3?style=for-the-badge&logo=redis&logoColor=black" alt="Upstash Redis" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
</p>

<p>
  <a href="#-architecture">Architecture</a> •
  <a href="#-dashboard-showcase">Dashboard</a> •
  <a href="#-thompson-sampling-engine">Algorithm</a> •
  <a href="#-stress-test-benchmarks">Benchmarks</a> •
  <a href="#-quick-start">Quick Start</a> •
  <a href="#-api--telemetry-reference">API & Telemetry</a>
</p>

</div>

---

## 🎯 What is Magnetar?

**Magnetar** (Smart Load Balancer 2.0) is an **adaptive, telemetry-driven edge load balancer** that learns worker reliability in real time instead of blindly splitting traffic across failing nodes.

Traditional strategies like **Round-Robin** or **Random** treat every downstream worker equally—even when two out of three nodes are returning `500 Internal Server Error`. Magnetar pairs a **Cloudflare Worker edge router** with a **Kafka telemetry pipeline** and a **Go Thompson Sampling learner** so routing decisions automatically converge on the healthiest workers while continuing to explore alternatives.

### ✨ Key Capabilities

| Capability | Details |
| :--- | :--- |
| 🧠 **Thompson Sampling Routing** | Models each worker's reliability as a $\text{Beta}(\alpha, \beta)$ posterior updated continuously from live HTTP outcomes |
| ⚡ **Edge-Native Proxy (`router`)** | Hono-based Cloudflare Worker supporting `roundRobin`, `random`, and `proprietry` (Thompson Sampling) modes |
| 📡 **Fire-and-Forget Kafka Telemetry** | Produces structured JSON records to Kafka (`telemetry` topic) via Confluent REST Proxy using `waitUntil` |
| 🛡️ **Graceful Fallback** | Automatically falls back to `random` selection if the Go learner is unreachable—traffic never stalls |
| 🎛️ **Per-Worker Fault Injection** | Override `MODE` (`All_Success`, `All_fail`, `percentage_fail`) and `PROCESSING_DELAY_MS` per worker on the fly |
| 📊 **Next.js Test-Bed Workbench** | Run single requests, batch tests, concurrent stress tests, inspect headers/bodies, and monitor worker fleet health |

---

## 🖥️ Dashboard Showcase

> Built-in **Magnetar Testbed** (`test-bed/`) for running concurrent load tests, injecting per-worker failure profiles, inspecting raw router headers, and verifying fleet health.

<table>
  <tr>
    <td width="33%" align="center">
      <strong>⚡ Live Stress Test</strong><br />
      <sub>Real-time progress, latency min/avg/max, throughput & success timeline</sub>
    </td>
    <td width="33%" align="center">
      <strong>📊 Metrics Overview</strong><br />
      <sub>Success vs failure breakdown, latency percentiles & worker distribution</sub>
    </td>
    <td width="33%" align="center">
      <strong>🛰️ Worker Fleet Status</strong><br />
      <sub>Live <code>/ping</code> health checks, per-worker success rate & average latency</sub>
    </td>
  </tr>
  <tr>
    <td><img src="./docs/images/ui-stress-test.png" alt="Magnetar Stress Test Live Statistics" width="100%" /></td>
    <td><img src="./docs/images/ui-metrics.png" alt="Magnetar Metrics Overview" width="100%" /></td>
    <td><img src="./docs/images/ui-workers.png" alt="Magnetar Worker Fleet Status" width="100%" /></td>
  </tr>
</table>

---

## 🏗️ Architecture

Every inbound request flows through the **Router**, which selects a downstream **Worker** according to the active algorithm, returns the response immediately, and emits a telemetry record asynchronously to **Kafka** for the **Go Learner**.

```mermaid
flowchart LR
    UI["🖥️ Next.js Test-Bed<br/>localhost:3000"] -->|"/api/router-service"| R["⚡ Edge Router<br/>Hono / CF Worker (:8787)"]
    R -->|"algo = roundRobin"| REDIS[("🟥 Upstash Redis<br/>Round-Robin Counter")]
    R -->|"algo = proprietry<br/>GET /recommendation"| L["🧠 Go Learner<br/>Thompson Sampling (:8090)"]
    R -->|"POST /service + overrides"| W1["⚙️ Worker 1"]
    R -->|"POST /service + overrides"| W2["⚙️ Worker 2"]
    R -->|"POST /service + overrides"| W3["⚙️ Worker 3"]
    R -.->|"waitUntil()<br/>POST /topics/telemetry"| KREST["🌉 Kafka REST Proxy<br/>(:8082)"]
    KREST --> KAFKA[("📨 Apache Kafka<br/>Topic: telemetry (:29092)")]
    KAFKA -->|"Consume telemetry"| L
    KUI["🔍 Kafka UI (:8080)"] -.-> KAFKA
```

### Architecture Evolution (SLaB 1.0 → Magnetar 2.0)

We moved from a heavy collector-worker + Postgres polling design to direct fire-and-forget Kafka REST publishing consumed by a dedicated Go learner service:

| Initial Draft (SLaB 1.0) | Final Settled Architecture (Magnetar 2.0) |
| :---: | :---: |
| <img src="./docs/images/basic-first-draft.png" alt="Initial Architecture Sketch" width="440" /> | <img src="./docs/images/final-setteled-arch.png" alt="Final Settled Architecture" width="440" /> |

> **TL;DR:** Telemetry flows straight from **Router → Kafka REST Proxy → Go Learner (Thompson Sampling) → Router**. Upstash Redis is used strictly for `roundRobin` state, and the learner consumes Kafka directly instead of relying on a fragile Redis buffer.

---

## 🧠 Thompson Sampling Engine

The Go learner ([`learner/main.go`](./learner/main.go)) treats each worker $i$ as an arm in a **Beta-Bernoulli Multi-Armed Bandit**:

1. **Telemetry Ingestion:** Consumes records from the `telemetry` Kafka topic and derives success (`outcome.success`, or `200 <= statusCode < 500`), incrementing `Successes` ($S_i$) or `Failures` ($F_i$) for `decision.workerUrl`.
2. **Posterior Modeling:** Maintains a Beta distribution per worker with uniform prior $\text{Beta}(1, 1)$:
   $$\alpha_i = S_i + 1, \qquad \beta_i = F_i + 1$$
3. **Stochastic Sampling (`GET /recommendation`):** Draws a sample $\theta_i \sim \text{Beta}(\alpha_i, \beta_i)$ for every tracked worker via Gamma sampling (`sampleGamma`) and routes the request to $\arg\max_i \theta_i$.
4. **Explore–Exploit Balance:** Unhealthy workers quickly accumulate failures and receive minimal traffic, while occasional sampling ensures recovering workers can regain traffic automatically.

---

## 📈 Stress Test Benchmarks

Under extreme degradation (**2 workers at 100% failure, 1 worker at 90% failure**, 1,000 requests):

| Round Robin (~3% Success) | Thompson Sampling (~9.3%–10% Success) |
| :---: | :---: |
| <img src="./docs/findings/Thomson-Sampling/rr.png" alt="Round Robin Stress Test Chart" width="460" /> | <img src="./docs/findings/Thomson-Sampling/thomson.png" alt="Thompson Sampling Stress Test Chart" width="460" /> |

- **Round Robin** splits traffic evenly (`1/3 × 0% + 1/3 × 0% + 1/3 × 10% ≈ 3.3%`), wasting ~67% of traffic on dead workers.
- **Thompson Sampling (`proprietry`)** identifies the least-failing node and concentrates traffic there, tripling effective throughput near the theoretical `10%` ceiling.
- When 2 workers fail at `100%` and 1 worker fails at `10%`, Thompson Sampling converges onto the healthy node and achieves **~90%–100% success** over short bursts (see [Phase 1 Findings PDF](./docs/findings/Magnetar%20Phase%20-%201%20Findings.pdf)).

---

## 📁 Repository Structure

```text
magnetar-main/
├── config/
│   └── workers.json          # Shared list of downstream worker URLs
├── docs/
│   ├── findings/             # Phase-1 PDF & Thompson Sampling benchmark charts
│   └── images/               # Hero banner, architecture sketches & UI screenshots
├── kafka/
│   └── docker-compose.yml    # KRaft Kafka (:29092), REST Proxy (:8082), Kafka UI (:8080)
├── learner/
│   ├── go.mod
│   └── main.go               # Go Kafka consumer + Beta-Bernoulli Thompson Sampling API (:8090)
├── router/
│   ├── src/
│   │   ├── index.ts          # Hono edge proxy + telemetry emitter
│   │   ├── help.ts           # roundRobin / random / proprietry selection logic
│   │   ├── lb/telemetry.ts   # Normalized RoutingTelemetryRecord builder
│   │   └── lib/              # Kafka REST producer, Learner client, Upstash Redis client
│   └── wrangler-example.jsonc
├── worker/
│   ├── src/index.ts          # Simulated Cloudflare Worker (/ping, POST /service)
│   └── wrangler.jsonc
├── test-bed/                 # Next.js 16 + Tailwind + Recharts interactive workbench (:3000)
└── test/                     # Bun Kafka REST Proxy smoke test
```

---

## 🚀 Quick Start

### Prerequisites
- **Docker** (for Kafka, REST Proxy, Kafka UI — and optionally the Go learner)
- **Go 1.25+** (or run via `golang:1.25-alpine` in Docker)
- **Bun / pnpm / Node.js** (for `router`, `worker`, and `test-bed`)

### 1. Start the Kafka Stack & Create Topic

```bash
cd kafka
docker compose up -d
```

This starts:
- **Kafka Broker:** `localhost:29092` (`magnetar-kafka:9092` inside Docker)
- **Kafka REST Proxy:** `http://localhost:8082`
- **Kafka UI:** `http://localhost:8080`

Create the `telemetry` topic (via Kafka UI at `:8080` or CLI):

```bash
docker exec magnetar-kafka kafka-topics \
  --bootstrap-server localhost:9092 \
  --create --if-not-exists \
  --topic telemetry --partitions 1 --replication-factor 1
```

### 2. Start the Go Learner (Thompson Sampling Brain)

```bash
cd learner
go run .
```

<details>
<summary>Optional: Run the learner in Docker (if Go isn't installed locally)</summary>

```bash
docker run -d --name magnetar-learner --network kafka_default -p 8090:8090 \
  -v "$(pwd)/learner:/app" -v "$(pwd)/config:/config:ro" -w /app \
  -e LEARNER_KAFKA_BROKERS=magnetar-kafka:9092 \
  -e LEARNER_WORKER_CONFIG=/config/workers.json \
  golang:1.25-alpine go run .
```

</details>

Verify the learner is healthy:

```bash
curl http://localhost:8090/healthz
curl http://localhost:8090/stats
```

### 3. Configure Workers & Router

1. **(Optional) Deploy your own workers** from `worker/`:
   - Update `worker/wrangler.jsonc` (change `name` per worker before deploying) and run `bun run deploy`.
   - Paste your worker URLs into [`config/workers.json`](./config/workers.json). *(Pre-configured workers are already listed by default.)*
2. **Configure `router/`**:
   ```bash
   cd router
   cp wrangler-example.jsonc wrangler.jsonc
   ```
   Update `vars` in `router/wrangler.jsonc`:
   ```jsonc
   "vars": {
     "KAFKA_URL": "http://localhost:8082",
     "LEARNER_URL": "http://localhost:8090",
     "UPSTASH_REDIS_REST_URL": "<your-upstash-url>",
     "UPSTASH_REDIS_REST_TOKEN": "<your-upstash-token>"
   }
   ```
   Install dependencies and start locally on `:8787`:
   ```bash
   pnpm i && pnpm dev
   ```

### 4. Launch the Test-Bed UI

```bash
cd test-bed
pnpm i
NEXT_PUBLIC_MAGNETAR_ROUTER_URL=http://localhost:8787 pnpm dev
```

Open **[http://localhost:3000](http://localhost:3000)**, switch to **Stress Test**, select **Local Wrangler Dev (`localhost:8787`)**, toggle **Worker Error Profiles**, and compare `Round Robin` vs `Proprietary`!

---

## 📡 API & Telemetry Reference

### Router (`:8787`)
Select the routing algorithm via query param (`?algo=proprietry`), header (`x-magnetar-algo: proprietry`), or JSON body (`"algo": "proprietry"`):

```bash
curl -X POST http://localhost:8787/service \
  -H "Content-Type: application/json" \
  -H "x-magnetar-algo: proprietry" \
  -d '{
    "routerConfig": {
      "workerProfiles": [
        { "workerUrl": "https://worker.apshabd.workers.dev/", "overrides": { "MODE": "All_fail" } },
        { "workerUrl": "https://worker2.apshabd.workers.dev", "overrides": { "MODE": "All_fail" } },
        { "workerUrl": "https://worker3.apshabd.workers.dev", "overrides": { "MODE": "percentage_fail", "PERCENTAGE_FAIL": 10 } }
      ]
    }
  }'
```

Response headers returned by the router:
- `x-magnetar-worker-url`: Downstream worker selected for the request
- `x-algo-used`: Algorithm executed (`roundRobin`, `random`, or `proprietry`)

### Learner Endpoints (`:8090`)
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/healthz` | Service health & UTC timestamp |
| `GET` | `/stats` | Per-worker `Successes`, `Failures`, and `LastUpdated` |
| `GET` | `/recommendation` | Samples $\text{Beta}(S_i+1, F_i+1)$ for all workers and returns the top `workerUrl` + full score breakdown |

### Kafka Telemetry Record (`telemetry` topic)

```json
{
  "version": 1,
  "telemetryId": "uuid",
  "capturedAt": "2026-12-02T00:00:00.000Z",
  "context": {
    "requestId": "uuid",
    "method": "POST",
    "path": "/service",
    "hasRequestBody": true
  },
  "decision": {
    "algo": "proprietry",
    "workerUrl": "https://worker3.apshabd.workers.dev",
    "targetUrl": "https://worker3.apshabd.workers.dev/service",
    "workerCount": 3
  },
  "outcome": {
    "statusCode": 200,
    "latencyMs": 115,
    "success": true
  },
  "reward": 1
}
```

---

<div align="center">

**Built by [Yug Patel](https://github.com/Yug-dev0)**

[![GitHub](https://img.shields.io/badge/GitHub-Yug--dev0-181717?style=for-the-badge&logo=github)](https://github.com/Yug-dev0)
[![Email](https://img.shields.io/badge/Email-yug.dev04%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:yug.dev04@gmail.com)

</div>
