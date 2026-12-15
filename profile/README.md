
FaultPlane builds infrastructure that helps AI agents and AI services stay reliable when connections fail, servers crash, or workloads increase.

## The FaultPlane Product Suite

| Product | What It Does | Model |
|:---|:---|:---|
| **FaultPlane Core Runtime** | Keeps AI sessions and streams running through connection failures. | Open Source |
| **FaultPlane Traffic Mesh** | Manages traffic and prevents service overload. | Open Source / Pro |
| **FaultPlane Shield™** | Controls AI spending and protects production workloads. | Pro / Enterprise |
| **FaultPlane InferGuard™** | Helps recover AI inference when GPU workers fail. | Commercial |

## Getting Started

Clone the repository and start FaultPlane:

```bash
git clone https://github.com/FaultPlane/FaultPlane.git
cd FaultPlane
go run ./cmd/daemon
```

Connect your AI application:

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://localhost:9090/v1",
    api_key="your-provider-key"
)
```

## Resources

| Platform | Official Link |
|:---|:---|
| Website | [faultplane.io](https://faultplane.io) |
| GitHub | [FaultPlane](https://github.com/FaultPlane) |
| LinkedIn | [FaultPlane](https://www.linkedin.com/company/faultplane) |
| X (Twitter) | [@FaultPlane](https://x.com/FaultPlane) |
| YouTube | [@FaultPlane](https://www.youtube.com/@FaultPlane) |
| Slack | [FaultPlane Community](https://community.faultplane.io) |

## Contributing

Contributions, bug reports, and developer feedback are welcome.

[Explore FaultPlane on GitHub](https://github.com/FaultPlane).

---

<div align="center">

# FAULTPLANE

**Infrastructure Built for AI Continuity.**

[Website](https://faultplane.io) · [GitHub](https://github.com/FaultPlane) · [LinkedIn](https://www.linkedin.com/company/faultplane)

</div>
