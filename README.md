# Constellation Demo

This repository provides a runnable, minimal demonstration of Tino's event-driven, local-first cognitive architecture.

## What it does

- **Event bus:** uses NATS to route events between services.
- **Task runner:** a simple pipeline (intake → research → plan → run → verify) implemented in Python.
- **Memory bus stub:** writes events to disk to simulate persistence.
- **Observer:** subscribes to all events and logs them, acting as an audit/logging service.

## Quick start

Clone and run with Docker Compose:

```
git clone https://github.com/d0tTino/constellation-demo.git
cd constellation-demo
docker compose up --build
```

In another terminal trigger a demo task:

```
curl -X POST http://localhost:8000/run-demo -H 'Content-Type: application/json' -d '{"payload": "Hello"}'
```

You'll see events flow through the bus and appear in the Observer logs.

## Architecture

```
User → orchestrator (FastAPI) → NATS → Memory stub / Observer
```

Events pass through NATS; the orchestrator publishes events for each pipeline stage; the memory stub stores events; the observer prints them.

## Limitations

- This is a minimal demo; not production-ready.
- No security/auth.

## Status

**Implemented:** basic event pipeline, memory stub, observer.  
**Planned:** UI dashboard, more complex tasks.
