<div align="right">

![Python 3.12+](https://img.shields.io/badge/python-3.12%2B-3776ab.svg?style=for-the-badge&logo=python&logoColor=white)
![asyncio](https://img.shields.io/badge/async--first-2EAD33.svg?style=for-the-badge)
![Status: blueprint](https://img.shields.io/badge/status-blueprint-ff6f00.svg?style=for-the-badge)
![License: MIT](https://img.shields.io/badge/license-MIT-yellow.svg?style=for-the-badge)

</div>

# 🚀 PyAgentGateway

**The blueprint for a Python SDK for production-ready multi-agent gateways.** Async-first, pluggable, and framework-agnostic.

> Why should I care? Every multi-agent setup reinvents the same plumbing: routing messages to the right agent, managing sessions, rate-limiting provider calls, and observing what happened. PyAgentGateway is the design for that layer — one `Gateway` that routes, one `Agent` interface to implement, with transports, providers, sessions, rate limiting, and observability as first-class concepts instead of afterthoughts.

**License:** MIT · **Status:** early-stage blueprint — the SDK is being built out from this design. The architecture below is the target, not the current code.

## ✨ Design goals

- **Async-first** — built on `asyncio` for high-throughput agent orchestration
- **Pluggable transports** — WebSocket, HTTP/2, gRPC, Unix sockets
- **Multi-provider** — OpenAI, Anthropic, Google, local models via Ollama
- **Session management** — stateful conversations with persistence
- **Rate limiting** — token bucket and leaky bucket algorithms
- **Observability** — OpenTelemetry integration out of the box

## Target architecture

```mermaid
flowchart LR
    C[Client<br/>any language] --> G[Gateway<br/>router]
    G --> A[Agent<br/>worker]
    G --> R[(Registry<br/>redis)]
```

```python
import asyncio
from pyagentgateway import Gateway, Agent

gateway = Gateway()

@gateway.agent("coder")
class CoderAgent(Agent):
    async def handle(self, message):
        return {"code": "print('hello world')"}

async def main():
    await gateway.start()
    result = await gateway.send("coder", {"task": "hello world"})
    print(result)

asyncio.run(main())
```

## 🛠️ Roadmap

- [ ] Core `Gateway` router + `Agent` interface on `asyncio`
- [ ] Transport plugins: WebSocket, HTTP/2, gRPC, Unix sockets
- [ ] Provider adapters: OpenAI, Anthropic, Google, Ollama
- [ ] Session persistence + registry backend
- [ ] Token-bucket / leaky-bucket rate limiting
- [ ] OpenTelemetry instrumentation
- [ ] Published package (`pip install pyagentgateway`) + docs

## 📄 License & security

MIT (license file to be added with the first packaged release).

Security: a gateway that routes to model providers will handle API keys and conversation content — the design calls for secrets via environment, never in code, and TLS on every transport. Provider credentials are out of scope for this repo until the first release.
