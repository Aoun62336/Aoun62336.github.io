---
title: "OpsProof"
category: "CLOUD RELIABILITY / KUBERNETES / OBSERVABILITY"
description: "A reliability operations workspace for tracking background jobs, investigating queue incidents, and verifying recovery through recorded evidence."
role: "Independent application, cloud infrastructure, and reliability engineering"
period: "2026"
order: 1
technologies:
  - Amazon EKS
  - Terraform
  - Kubernetes
  - OpenTelemetry
  - Redis Streams
flow:
  - Job API
  - PostgreSQL
  - Redis Streams
  - Worker
  - Independent verification
source: "https://github.com/Aoun62336/OpsProof"
---

## Context

OpsProof is a reliability operations workspace for applications that process background jobs. I built it to investigate what happens when a queue backs up, a worker stops, or an alert fires while work is still in progress. The operator console brings job status, experiments, incidents, and recovery results into one place.

## Application architecture

The React and TypeScript console talks to a FastAPI control plane. A separate workload accepts jobs and records their status. The job API saves each submission and its pending queue message in one PostgreSQL transaction. A dispatcher sends that message to Redis Streams, and the worker records the durable result in PostgreSQL. If a message is delivered again, PostgreSQL checks the current worker claim before accepting completion.

## Controlled recovery

A Queue Burst experiment submits a batch of jobs and records their IDs. When an alert fires, the operator can review queue depth and worker readiness. On the supported local Kubernetes target, the operator can approve restoring one stopped worker. The approval expires, and the action worker checks eligibility again before it acts.

A separate evidence worker verifies the submitted jobs, worker readiness, and alert resolution. When the available evidence cannot confirm the outcome, OpsProof records it as indeterminate.

## AWS infrastructure and delivery

I used Terraform to provision a temporary AWS environment with Amazon EKS and private Amazon RDS for the control plane. The operator console was accessed privately. A separate public HTTPS endpoint routed through API Gateway and an internal Application Load Balancer to an isolated ingress probe.

I used Helm and Argo CD for local Kubernetes delivery. GitHub Actions runs pull-request checks and supports approved container releases to GHCR. The release workflow scans images with Trivy and generates CycloneDX software bills of materials.

## Observability and verification

Prometheus and Alertmanager track workload health and queue alerts. OpenTelemetry sends logs to Loki and traces to Tempo, and Grafana brings the signals together for investigation.

On December 2, 2026, the temporary EKS run recorded five submitted jobs, five verified completions, and zero failures. The teardown audit found zero outstanding resources among 59 recorded deployment identities.

The local Kubernetes evidence includes six fault scenarios. In a separate scaling comparison, the median job-completion p95 across three accepted trials per mode was 101.43 seconds with fixed replicas, 102.27 seconds with API autoscaling, and 35.42 seconds with KEDA worker scaling. These results describe the controlled local benchmark. The EKS run used one observed worker replica with recovery disabled.

## Engineering decisions

### Why verify by job ID?

Queue depth tells me how much work is waiting. Checking job IDs tells me whether the specific work submitted by an experiment reached a durable outcome.

### Why require approval for recovery?

A recovery action changes the workload. Fresh observations, an expiring approval, and a narrowly scoped worker make the change easier to review and control.

### Why scale the workers from queue signals?

The API accepts jobs and the workers process them. Redis Streams lag and pending entries give the worker scaler signals tied to the work waiting to run.

## What this project demonstrates

OpsProof connects background-job processing, Kubernetes delivery, observability, and incident investigation. The main engineering lesson was to define what successful recovery looks like before running an action, then verify it against the exact work affected.
