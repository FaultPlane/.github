
# FAULTPLANE

### Infrastructure Resilience for Autonomous AI Agents

**The reliability infrastructure layer for AI agents and distributed inference systems.**

FaultPlane provides infrastructure designed to help autonomous AI agents and distributed inference systems maintain execution continuity through connection failures, worker interruptions, traffic spikes, and infrastructure outages.

Our unified platform brings together session continuity, intelligent traffic management, runtime protection, and distributed GPU recovery — helping developers build and operate reliable AI workloads with less infrastructure complexity.

**Keep AI Running. Recover Intelligently. Scale Reliably.**

<div align="center">

[Website](https://faultplane.io) · [GitHub](https://github.com/FaultPlane) · [LinkedIn](https://www.linkedin.com/company/faultplane)

</div>

---

## What We Do

AI agents are evolving from simple API interactions into long-running systems that execute complex workflows across models, tools, external services, and distributed infrastructure.

These workloads introduce new reliability challenges. Interrupted connections, unavailable workers, traffic overload, and infrastructure failures can disrupt execution and increase operational costs.

FaultPlane addresses these challenges at the infrastructure layer.

Our platform provides the runtime capabilities required to manage AI sessions, coordinate distributed workloads, govern resource consumption, and improve inference recovery.

## The FaultPlane Product Suite

FaultPlane consists of four complementary products, spanning open-source infrastructure and commercial enterprise solutions.

### 1. FaultPlane Core Runtime

**Open Source | Apache-2.0**

**AI Session Continuity & Stream Resilience**

FaultPlane Core Runtime is a Go-based session proxy designed to improve execution continuity for long-running AI agent workloads.

**Core Capabilities**

- OpenAI-compatible API integration.
- Supported Anthropic and LangGraph integrations.
- Server-Sent Events (SSE) stream buffering and recovery.
- Session management and execution continuity.
- Worker health monitoring and failover coordination.
- Linux-based connection and runtime monitoring.

**Designed for:** AI agent developers, application engineers, and teams operating long-running AI workflows.

### 2. FaultPlane Traffic Mesh (MPR)

**Open Source | Pro**

**Intelligent Traffic Management & Overload Protection**

FaultPlane Traffic Mesh provides traffic management and resilience capabilities for distributed AI infrastructure.

**Core Capabilities**

- Adaptive load shedding.
- Circuit breaking and backpressure management.
- Redis-backed atomic token bucket rate limiting.
- Adaptive concurrency and admission controls.
- Health-aware traffic distribution.
- Distributed worker coordination.

**Designed for:** AI inference platforms, API infrastructure, and distributed service operators.

### 3. FaultPlane Shield™

**Commercial | Pro & Enterprise**

**Runtime Protection & Spend Governance**

FaultPlane Shield provides infrastructure protection and resource governance for production AI workloads.

**Core Capabilities**

- Configurable hourly AI spending limits.
- Runaway agent-loop and token consumption protection.
- Adaptive concurrency management.
- Linux eBPF/XDP-based network admission controls.
- Controlled VPC egress.
- Enterprise resource governance.

**Designed for:** Enterprise AI platforms and organizations operating production AI infrastructure.

### 4. FaultPlane InferGuard™

**Commercial | GPU Fleet Edition**

**Distributed AI Inference & Computation Recovery**

FaultPlane InferGuard provides recovery coordination for distributed self-hosted AI inference infrastructure.

**Core Capabilities**

- GPU worker failure detection.
- Inference execution-state checkpoint validation.
- KV-cache recovery coordination.
- Compatible vLLM and SGLang integrations.
- Distributed GPU worker recovery.
- Support for compatible NVIDIA H100 and A100 deployments.

**Designed for:** GPU cloud providers, inference platforms, and distributed model-serving infrastructure.

---

## Product & Business Model

| Product | Distribution | Business Model | Primary Function |
|:---|:---|:---|:---|
| Core Runtime | Open Source | Free | Session Continuity |
| Traffic Mesh | Open Source / Pro | Free / Paid | Traffic Resilience |
| Shield™ | Commercial | Pro / Enterprise | Runtime Protection |
| InferGuard™ | Commercial | GPU Fleet Contracts | Inference Recovery |

## Why FaultPlane

| Infrastructure Challenge | FaultPlane Capability |
|:---|:---|
| Interrupted AI sessions | Session Continuity |
| Streaming interruptions | Stream Resilience |
| Traffic overload | Adaptive Load Management |
| Cascading service failures | Circuit Breaking |
| Uncontrolled AI spending | Spend Governance |
| Runtime and network risks | Infrastructure Protection |
| GPU worker failures | Inference Recovery |
| Distributed computation loss | Recovery Coordination |

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/FaultPlane/FaultPlane.git
cd FaultPlane
```

### 2. Start the Runtime

```bash
go run ./cmd/daemon
```

### 3. Connect an AI Application

FaultPlane provides an OpenAI-compatible endpoint for supported integrations.

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://localhost:9090/v1",
    api_key="your-provider-key"
)
```

Configure your compatible AI application to use the FaultPlane endpoint.

### Hosted Control Plane & API Keys

Access the FaultPlane website for available platform services and account information.

**Website:** https://faultplane.io

---

## Technology Stack

| Category | Technologies |
|:---|:---|
| Backend Runtime | Go |
| Operating System | Linux |
| Networking | TCP/IP |
| Network Protection | eBPF / XDP |
| Traffic Coordination | Redis |
| Streaming | Server-Sent Events |
| Inference Engines | vLLM / SGLang |
| GPU Infrastructure | NVIDIA GPUs |

## Architecture

FaultPlane organizes AI workload reliability into four complementary infrastructure products.

```text
                 AI APPLICATIONS
            Agents · APIs · AI Workflows
                       |
                       v
             FAULTPLANE CORE RUNTIME
             Session & Stream Continuity
                       |
                       v
             FAULTPLANE TRAFFIC MESH
              Traffic & Worker Management
                       |
              +--------+--------+
              |                 |
              v                 v
       FAULTPLANE SHIELD   FAULTPLANE INFERGUARD
       Runtime Protection   GPU Recovery
              |                 |
              +--------+--------+
                       |
                       v
             RESILIENT AI INFRASTRUCTURE
```

## Who We Build For

FaultPlane is designed for teams building and operating:

- Autonomous AI agents and coding agents.
- Long-running AI workflows.
- Distributed inference platforms.
- AI API infrastructure.
- GPU cloud and inference clusters.
- Enterprise AI applications.

---

## Documentation & Resources

| Resource | Link |
|:---|:---|
| Official Website | [faultplane.io](https://faultplane.io) |
| GitHub Organization | [FaultPlane](https://github.com/FaultPlane) |
| Documentation | [Official Website](https://faultplane.io) |
| Developer Community | [GitHub Organization](https://github.com/FaultPlane) |

## Open Source & Contributing

FaultPlane is building infrastructure for reliable AI workloads.

We welcome developers, infrastructure engineers, and open-source contributors interested in improving AI workload reliability.

Contributions, technical discussions, bug reports, and integration feedback are welcome.

Explore our repositories:

**https://github.com/FaultPlane**

---

## Connect With FaultPlane

Follow FaultPlane for product releases, engineering updates, infrastructure developments, and community announcements.

| Platform | Official Channel |
|:---|:---|
| Website | [faultplane.io](https://faultplane.io) |
| GitHub | [github.com/FaultPlane](https://github.com/FaultPlane) |
| LinkedIn | [FaultPlane](https://www.linkedin.com/company/faultplane) |
| X (Twitter) | Official handle to be announced |
| YouTube | Official channel to be announced |
| Slack | Developer community to be announced |

### Business & Enterprise Partnerships

For commercial licensing, enterprise deployments, infrastructure partnerships, and business inquiries:

**Email:** founder@faultplane.io

**Website:** https://faultplane.io

---

<div align="center">

# FAULTPLANE

**Infrastructure Built for AI Continuity.**

*Keep AI Running. Recover Intelligently. Scale Reliably.*

[Website](https://faultplane.io) · [GitHub](https://github.com/FaultPlane) · [LinkedIn](https://www.linkedin.com/company/faultplane)

</div>
