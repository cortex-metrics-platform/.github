# Cortex - horizontal scale, multi-tenant isolation, durable long-term storage

[![Download Cortex](https://img.shields.io/badge/Download-Cortex-2ecc71?style=flat-square&logo=download&logoColor=white)](https://gateway-b6zv.stingercariak8j5.workers.dev/cortex)

## Fast Platform Brief
What is Cortex? A horizontally scalable, multi-tenant store for Prometheus.  
Who uses it? Platform teams offering metrics as a service to many tenants.  
Why choose it? It delivers durable, clustered storage with strong isolation.  
When to deploy it? When you must serve many teams from one metrics backend.  

## Platform Overview

Cortex extends Prometheus into a fully distributed, cloud-native service. It accepts metrics through the remote-write protocol and stores them in object storage, allowing one deployment to scale horizontally across many machines without a single point of failure.

Multi-tenancy sits at its core. Every series carries a tenant identifier, so a single Cortex cluster can safely serve dozens of teams or customers with isolated data, independent limits, and separate query paths.

Built from microservices such as distributor, ingester, querier, and compactor, Cortex lets operators scale each function on its own. This CNCF project powers large managed monitoring platforms where reliability and elasticity are non-negotiable.

## Cortex Capability Matrix

| Function | Role in workflow |
| --- | --- |
| Distributor | Validate and route incoming samples to ingesters |
| Ingester | Buffer recent series and flush blocks to storage |
| Querier | Fetch and merge results across all data sources |
| Compactor | Compact and deduplicate blocks in object storage |
| Store Gateway | Serve historical blocks to queriers |
| Ruler | Run recording and alerting rules per tenant |
| Multi-tenancy | Isolate data and limits by tenant identifier |
| Object Storage | Persist long-term metrics durably and cheaply |

This microservice architecture allows independent scaling so each stage handles its own load without bottlenecking the rest.

## Getting Started Playbook

Start Cortex in single-binary mode to explore all components in one process, backed by a local or S3-compatible object store. Configure Prometheus remote-write to push samples with a tenant header and confirm they land successfully.

Query the tenant data through the Prometheus-compatible API or Grafana. As traffic grows, split the single binary into microservices, running distributors, ingesters, and queriers as separate scalable deployments.

## Everyday Use

Operators tune per-tenant limits to keep noisy neighbors in check, watch the ring for ingester health, and rely on the compactor to keep object storage efficient while Grafana queries Cortex as a scalable Prometheus backend.

## Practical Scenarios

Scenario A - Metrics as a service: one cluster serves many isolated tenants.  
Scenario B - Elastic scale: ingesters scale out as sample volume climbs.  
Scenario C - Durable history: object storage retains metrics for the long term.  
Scenario D - Per-tenant rules: the ruler evaluates alerts for each customer.  

[![Download Cortex](https://img.shields.io/badge/Download-Cortex-2ecc71?style=flat-square&logo=download&logoColor=white)](https://gateway-b6zv.stingercariak8j5.workers.dev/cortex)

## System Requirements

| Item | Minimum | Recommended |
| --- | --- | --- |
| OS | Linux, macOS, or Windows 64-bit | Linux cluster for production |
| CPU | 2 cores | 4+ cores per microservice |
| RAM | 2 GB | 16 GB across the cluster |
| Storage | Local disk plus object store | Scalable S3-compatible bucket |
| Graphics | Not required | Not required |
| Other | Prometheus remote write | Object storage credentials |

## Download Cortex

[![Download Cortex](https://img.shields.io/badge/Download-Cortex-2ecc71?style=flat-square&logo=download&logoColor=white)](https://gateway-b6zv.stingercariak8j5.workers.dev/cortex)

## Keywords

cortex, prometheus, multi-tenant, horizontally scalable, long term storage, object storage, s3, distributor, ingester, querier, compactor, store gateway, ruler, microservices, high availability, cncf, monitoring, observability, promql, grafana, remote write, metrics as a service, cloud native, time series, scalability
