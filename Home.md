[![Evento: the Java framework to build RECQ architectures](assets/headline.png)](https://www.eventoframework.com/)

# Evento Framework Wiki

**Evento** is a Java framework for building distributed, event-sourced CQRS systems on the
[RECQ](https://www.eventoframework.com/recq-patterns/) (Reactive, Event-driven Commands & Queries)
architecture pattern.

This wiki is the **engineering reference**: how the framework is built, why it is built that way,
and what an operator needs to know to run it. For tutorials, API guides and the getting-started
path, see the user documentation at **[docs.eventoframework.com](https://docs.eventoframework.com/)**.

| | |
|---|---|
| **Current release** | `v2.4.0` |
| **Toolchain** | JDK 25 · Gradle 9.6.1 · Spring Boot 4.1.0 |
| **Licence** | Client libraries Apache-2.0, everything else Apache-2.0 with the Commons Clause — see [LICENSE.txt](https://github.com/EventoFramework/evento-framework/blob/main/LICENSE.txt) |
| **Artifacts** | [Maven Central](https://central.sonatype.com/artifact/com.eventoframework/evento-bundle) · [Docker Hub](https://hub.docker.com/r/eventoframework/evento-server) |

---

## The two runtime components

| Component | Role |
|---|---|
| **Evento Server** | Central broker — bundle registry, event store, command routing, query routing, performance store |
| **Evento Bundle** | Application unit — hosts domain components (`@Aggregate`, `@Projector`, `@Saga`, `@Service`, `@Observer`, `@Projection`, `@Invoker`) and connects to the server over TCP |

Bundles register their handler types with the server at startup. **All** inter-bundle communication —
commands, queries, events — flows through the server broker; bundles never talk directly to each other.

---

## Start here

* **New to the codebase?** → [Architecture Overview](Architecture-Overview)
* **Writing your first bundle?** → [Getting Started](Getting-Started)
* **Running Evento in production?** → [Server Configuration](Server-Configuration), [Throughput and Capacity](Throughput-and-Capacity), [Observability](Observability)
* **Coming from v1?** → [Migrating from v1](Migrating-from-v1)
* **Contributing?** → [Building and Testing](Building-and-Testing), [Contributing and Conventions](Contributing-and-Conventions)

---

## Page index

### Concepts and internals

| Page | What it covers |
|---|---|
| [Architecture Overview](Architecture-Overview) | Module map, layer boundaries, the ten load-bearing design decisions |
| [Wire Protocol](Wire-Protocol) | CBOR framing, the sealed `Message` hierarchy, chunking, the handshake |
| [Server Bus](Server-Bus) | `BusLifecycle` and the registries, routing, correlation, exactly-once QoS |
| [Bundle Client](Bundle-Client) | Client state machine, reconnect, inbound dispatch, dedup |
| [Consumer Engines](Consumer-Engines) | Projector / saga / observer engines and the five consumer SPIs |
| [Parallel Consumers](Parallel-Consumers) | Opt-in parallel consumption, what it trades away, and how to buy it back |
| [Consumer State Store](Consumer-State-Store) | JDBC schema, locking, and connection-pool sizing |

### Operations

| Page | What it covers |
|---|---|
| [Server Configuration](Server-Configuration) | Spring properties, Docker image, deployment shape |
| [Throughput and Capacity](Throughput-and-Capacity) | The capacity model, congestion collapse, and the detection playbook |
| [Observability](Observability) | Micrometer meters, health checks, structured log events |
| [Security Model](Security-Model) | Handshake authentication, TLS, deserialization hardening, REST auth |
| [Server REST API](Server-REST-API) | Controller surface behind the GUI |
| [Troubleshooting](Troubleshooting) | Symptom-first index of the known failure modes |

### Project

| Page | What it covers |
|---|---|
| [Building and Testing](Building-and-Testing) | Toolchain, the full test command, integration-test harnesses |
| [Contributing and Conventions](Contributing-and-Conventions) | Commit format, code conventions, PR process |
| [Migrating from v1](Migrating-from-v1) | Everything that broke in 2.0 and what replaced it |
| [Release History](Release-History) | Version timeline and what each release introduced |
| [Glossary](Glossary) | Terms used throughout the framework and this wiki |

---

## Where the sources of truth live

This wiki summarises and organises material maintained in the repository. When the two disagree,
**the repository wins**:

| Topic | Authoritative file |
|---|---|
| Architecture, design decisions, conventions | [`.claude/ARCHITECTURE.md`](https://github.com/EventoFramework/evento-framework/blob/main/.claude/ARCHITECTURE.md) |
| Release-by-release changes | [`CHANGELOG.md`](https://github.com/EventoFramework/evento-framework/blob/main/CHANGELOG.md) |
| Contribution process | [`CONTRIBUTING.md`](https://github.com/EventoFramework/evento-framework/blob/main/CONTRIBUTING.md) |
| Security policy and disclosure | [`SECURITY.md`](https://github.com/EventoFramework/evento-framework/blob/main/SECURITY.md) |
| Governance and maintainers | [`GOVERNANCE.md`](https://github.com/EventoFramework/evento-framework/blob/main/GOVERNANCE.md) · [`MAINTAINERS.md`](https://github.com/EventoFramework/evento-framework/blob/main/MAINTAINERS.md) |

---

## Getting help

* **Questions and usage help** → [SUPPORT.md](https://github.com/EventoFramework/evento-framework/blob/main/SUPPORT.md)
* **Bugs and feature requests** → [Issues](https://github.com/EventoFramework/evento-framework/issues)
* **Security vulnerabilities** → *do not open an issue*; follow [SECURITY.md](https://github.com/EventoFramework/evento-framework/blob/main/SECURITY.md)
