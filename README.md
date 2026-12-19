<div align="center">

# Kostiantyn Nesterenko

### Senior Full-Stack Engineer · C# / .NET · React · AI Engineering

I build financial applications and real-time systems, from the user interface to production infrastructure.

[![GitHub followers](https://img.shields.io/github/followers/nesterenko-kv?style=flat-square&logo=github&label=Followers)](https://github.com/nesterenko-kv?tab=followers)
![Profile views](https://komarev.com/ghpvc/?username=nesterenko-kv&style=flat-square&label=Profile+views)

</div>

## About me

I’m a full-stack engineer with 9+ years of experience building software in C# and .NET. I use React, Angular, and TypeScript to build interfaces for financial and data-intensive applications.

I led a five-person engineering team and took a cryptocurrency exchange feature from architecture to launch. My current work combines payment reconciliation, LLM integration, and real-time data streaming.

## Current focus

- Building a payment reconciliation application with **React 19**, **TypeScript**, and **.NET**
- Using LLM tool calling and Structured Outputs with JSON Schema to extract payment details for human review
- Migrating a production streaming service from Python to **.NET 10** with my team
- Managing backpressure for slow WebSocket clients and profiling memory use under load
- Using Codex, Claude Code, and MCP integrations for development, debugging, and code review

## Featured projects

<table>
<tr>
<td width="50%" valign="top">

### [Tailbook](https://github.com/nesterenko-kv/tailbook)

A modular-monolith and monorepo platform for grooming-salon operations.

**Highlights**

- .NET 10 backend
- ASP.NET Core and EF Core
- Modular bounded contexts
- Outbox-based infrastructure
- Multiple web applications
- Redis and PostgreSQL
- Docker Compose environments
- CI, coverage, and container scanning
- ADRs and operational runbooks

</td>
<td width="50%" valign="top">

### [Geohash.NET](https://github.com/nesterenko-kv/geohash)

A lightweight, performance-oriented C# library for encoding and decoding string and integer geohashes.

**Highlights**

- String and 64-bit geohashes
- Bit interleaving and base32 encoding
- Prefix-based spatial indexing
- BenchmarkDotNet analysis
- Low-allocation implementation
- Detailed algorithm documentation

</td>
</tr>
</table>

## Technology stack

### Backend

<p>
  <img src="https://skillicons.dev/icons?i=cs,dotnet,postgres,mysql,redis,rabbitmq" alt="Backend technologies" />
</p>

`C#` · `.NET` · `ASP.NET Core` · `Minimal APIs` · `REST` · `gRPC`  
`WebSockets` · `SignalR` · `EF Core` · `Dapper` · `SQL Server`  
`PostgreSQL` · `MySQL` · `Redis` · `ClickHouse` · `RabbitMQ`

### Frontend

`TypeScript` · `React` · `Angular` · `TanStack Query` · `Zustand` · `Redux` · `Tailwind CSS`

### AI engineering

`LLM integration` · `Tool calling` · `Structured Outputs` · `JSON Schema` · `Human-in-the-loop validation`

### Infrastructure and observability

<p>
  <img src="https://skillicons.dev/icons?i=docker,kubernetes,grafana,elasticsearch,githubactions,gitlab" alt="Infrastructure technologies" />
</p>

`Docker` · `Kubernetes` · `GitHub Actions` · `GitLab CI`  
`OpenTelemetry` · `Prometheus` · `Grafana` · `Elasticsearch` · `Sentry`

## Engineering principles

```text
Measure before optimizing.
Make ownership explicit.
Treat cancellation as part of the contract.
Prefer deterministic regression tests for concurrency bugs.
Keep abstractions only when they remove real complexity.
Production behavior matters more than architectural diagrams.
```

## Areas I enjoy working on

```csharp
public sealed record EngineeringInterests(
    bool DistributedSystems = true,
    bool HighLoadBackends = true,
    bool AsyncAndConcurrency = true,
    bool PerformanceEngineering = true,
    bool StreamingAndWebSockets = true,
    bool Observability = true,
    bool ProductionReliability = true);
```

## GitHub activity

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=nesterenko-kv&show_icons=true&hide_border=true&theme=transparent&rank_icon=github" alt="Kostiantyn's GitHub statistics" />

<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=nesterenko-kv&layout=compact&hide_border=true&theme=transparent&langs_count=8" alt="Most used languages" />

</div>

---

<div align="center">

**Backend systems should be fast, observable, predictable, and boring to operate.**

</div>
