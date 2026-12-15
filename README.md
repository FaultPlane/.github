
<div align="center">

# FAULTPLANE

### Infrastructure Resilience for Autonomous AI Agents

**Keep AI agents running through infrastructure failures.**

Session continuity, stream resilience, and runtime protection for long-running AI workloads.

<br/>

<a href="https://faultplane.io">
  <img src="https://img.shields.io/badge/WEBSITE-faultplane.io-2563EB?style=for-the-badge" />
</a>
<a href="https://github.com/FaultPlane">
  <img src="https://img.shields.io/badge/GITHUB-FaultPlane-181717?style=for-the-badge&logo=github" />
</a>
<a href="https://www.linkedin.com/company/faultplane">
  <img src="https://img.shields.io/badge/LINKEDIN-FaultPlane-0A66C2?style=for-the-badge&logo=linkedin" />
</a>

<br/><br/>

![AI Infrastructure](https://img.shields.io/badge/AI-INFRASTRUCTURE-2563EB?style=flat-square)
![Linux](https://img.shields.io/badge/LINUX-RUNTIME-FCC624?style=flat-square&logo=linux&logoColor=black)
![Go](https://img.shields.io/badge/GO-BACKEND-00ADD8?style=flat-square&logo=go&logoColor=white)
![Open Source](https://img.shields.io/badge/OPEN_SOURCE-TECHNOLOGY-2EA44F?style=flat-square)

</div>

---

## About FaultPlane

Modern AI agents execute complex, long-running workflows involving coding, research, inference, and external API interactions.

Infrastructure interruptions can disrupt these workflows, resulting in lost progress, interrupted streams, repeated execution, and unnecessary compute costs.

**FaultPlane is building infrastructure designed to improve session continuity and runtime resilience for autonomous AI agents.**

## Why FaultPlane

Traditional load balancers route incoming traffic but do not inherently preserve application execution progress when an active connection fails.

Durable workflow platforms such as Temporal provide workflow recovery through their own programming models, which generally require application-level integration.

FaultPlane takes an infrastructure-focused approach to AI workload reliability.

| Capability | FaultPlane's Focus |
|---|---|
| Session Continuity | Preserving execution progress |
| Stream Resilience | Managing interrupted connections |
| Worker Failover | Supporting standby recovery |
| Runtime Protection | Resource and cost governance |
| Integration | Minimizing application changes |

## Quick Start

Start the FaultPlane runtime:

```bash
git clone https://github.com/FaultPlane/FaultPlane.git
cd FaultPlane
go run ./cmd/daemon
```

Connect an OpenAI-compatible application:

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://localhost:9090/v1",
    api_key="your-provider-key"
)
```

Configure your compatible AI application to use the FaultPlane endpoint.

## Core Products

### FaultPlane Core Runtime

An open-source runtime project focused on resilient AI session handling and infrastructure-level stream management.

**Technology Focus**

- Go-based session proxy architecture
- OpenAI-compatible API integration
- Linux socket-level monitoring
- Stream buffering and recovery
- Distributed worker coordination

### FaultPlane Shield™ Pro

A commercial infrastructure protection offering designed for production AI workloads.

**Product Focus**

- Runtime spending controls
- Adaptive concurrency management
- eBPF/XDP-based network protection
- GPU fleet resource governance
- Controlled VPC egress

## Technology Stack

<div align="center">

![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![TCP/IP](https://img.shields.io/badge/TCP%2FIP-1F6FEB?style=for-the-badge)
![eBPF](https://img.shields.io/badge/eBPF-5B4BDB?style=for-the-badge)
![AI](https://img.shields.io/badge/AI_APIs-111827?style=for-the-badge)

</div>

## Who We Build For

- AI infrastructure companies
- Autonomous AI agent developers
- GPU cloud providers
- AI inference platforms
- Enterprise engineering teams

---

## Connect With FaultPlane

<div align="center">

**Building resilient infrastructure for the next generation of AI.**

<br/>

<a href="https://faultplane.io">Website</a> ·
<a href="https://github.com/FaultPlane">GitHub</a> ·
<a href="https://www.linkedin.com/company/faultplane">LinkedIn</a>

<br/><br/>

**Business & Enterprise Partnerships**

founder@faultplane.io

<br/>

---

### FAULTPLANE
*Infrastructure Built for AI Continuity.*

</div>
