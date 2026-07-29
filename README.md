# 🚀 PyAgentGateway

> A Python SDK for building production-ready multi-agent gateways.
> Async-first, pluggable, and framework-agnostic.

[![Python 3.12+](https://img.shields.io/badge/python-3.12+-blue.svg)](https://www.python.org/)
[![Python 3.11](https://img.shields.io/badge/python-3.11-green.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## Features

- **Async-first**: Built on `asyncio` for high-throughput agent orchestration
- **Pluggable transports**: WebSocket, HTTP/2, gRPC, Unix sockets
- **Multi-provider**: OpenAI, Anthropic, Google, local models via Ollama
- **Session management**: Stateful conversations with persistence
- **Rate limiting**: Token bucket and leaky bucket algorithms
- **Observability**: OpenTelemetry integration out of the box

## Quickstart

```bash
pip install pyagentgateway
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

## Architecture

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Client    │────▶│   Gateway   │────▶│   Agent     │
│  (any lang) │     │  (router)   │     │  (worker)   │
└─────────────┘     └─────────────┘     └─────────────┘
                           │
                    ┌──────┴──────┐
                    │  Registry   │
                    │  (redis)    │
                    └─────────────┘
```

## Installation

```bash
# Basic
pip install pyagentgateway

# With all transports
pip install pyagentgateway[all]

# Development
pip install pyagentgateway[dev]
```

## Documentation

- [Getting Started](docs/getting-started.md)
- [Architecture](docs/architecture.md)
- [API Reference](docs/api.md)
- [Deployment](docs/deployment.md)

## License

MIT