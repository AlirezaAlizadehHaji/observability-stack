# observability-stack

One-command full observability stack: **Prometheus + Grafana + Loki + Jaeger + OpenTelemetry Collector** — the same stack I deployed across 12 distributed .NET microservices at MVM Co.

## Stack

| Signal | Collector | Storage | UI |
|--------|-----------|---------|-----|
| **Traces** | OTel Collector | Jaeger | Jaeger UI |
| **Metrics** | OTel Collector | Prometheus | Grafana |
| **Logs** | OTel Collector | Loki | Grafana |

All three signals flow through a **single OpenTelemetry Collector** — your app sends to one endpoint (`localhost:4317`) and the collector fans out.

## Quick Start

```bash
docker compose up -d
```

| Service | URL | Credentials |
|---------|-----|-------------|
| Grafana | http://localhost:3000 | admin / admin |
| Jaeger UI | http://localhost:16686 | — |
| Prometheus | http://localhost:9090 | — |
| Kibana (Loki) | via Grafana | — |
| Sample App | http://localhost:8080/health | — |

## Instrumenting your .NET app

Add three packages:
```bash
dotnet add package OpenTelemetry.Extensions.Hosting
dotnet add package OpenTelemetry.Instrumentation.AspNetCore
dotnet add package OpenTelemetry.Exporter.OpenTelemetryProtocol
```

Then in `Program.cs`:
```csharp
builder.Services.AddOpenTelemetry()
    .WithTracing(t => t
        .AddAspNetCoreInstrumentation()
        .AddOtlpExporter(o => o.Endpoint = new Uri("http://localhost:4317")))
    .WithMetrics(m => m
        .AddAspNetCoreInstrumentation()
        .AddOtlpExporter(o => o.Endpoint = new Uri("http://localhost:4317")));
```

Set `OTEL_SERVICE_NAME=your-service` and every trace, metric, and log from your app appears in Grafana and Jaeger automatically.

## Architecture

```
[Your App]
    │  OTLP gRPC :4317
    ▼
[OTel Collector]
    │
    ├──── Traces  ──▶ [Jaeger]
    ├──── Metrics ──▶ [Prometheus] ──▶ [Grafana]
    └──── Logs    ──▶ [Loki]      ──▶ [Grafana]
```

## Production notes

- The OTel Collector is the recommended path for production: it buffers, batches, retries, and lets you swap backends without touching app code.
- Loki + Grafana replaces the ELK stack for structured logs at significantly lower resource cost.
- Jaeger's `all-in-one` image is for dev only — use the distributed deployment for production.
