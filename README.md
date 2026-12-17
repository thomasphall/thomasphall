![Thomas Hall • Practical OpenShift Architecture](brand/linkedin-banner.png)

# Thomas Hall

Staff OpenShift Solutions Architect at Red Hat · Houston, Texas

I help teams move workloads from VMware to OpenShift and plan what happens after cutover. I write about VM availability, cluster maintenance and the cost of running AI in production.

[Technical blog](https://thomasphall.github.io/) · [LinkedIn](https://www.linkedin.com/in/thomasphall) · [X](https://x.com/thomasphall_pro) · [Blog source](https://github.com/thomasphall/thomasphall.github.io)

## Labs and tools

- [Did the guest restart?](https://github.com/thomasphall/openshift-virtualization-labs) — Replay an OpenShift Virtualization guest outage and check VM identity, boot ID and alert state across three recorded observations.
- [Plan a VMware cutover](https://github.com/thomasphall/vmware-to-openshift) — Test a migration wave against its outage window using final deltas and per-VM throughput. Includes a 24-point production readiness workbook.
- [OpenShift architecture calculators](https://github.com/thomasphall/openshift-architecture-tools) — Run seven browser-based planning tools offline for VM sizing, maintenance, migration, GPUs, upgrades and inference costs.
- [Measure inference latency](https://github.com/thomasphall/openshift-ai-labs) — Compare time to first token by cache mode and replica placement using a local CSV of request timings.
- [ACM virtualization label overlay](https://github.com/thomasphall/openshift-gitops) — Render an opt-in label for two managed clusters while preserving existing metadata and leaving a third cluster unchanged.
- [Plan for a missing GPU host](https://github.com/thomasphall/homelab-architecture) — Explore a sanitized home lab design with always-on storage and optional GPU compute. Simulate outages without connecting to any device.

## Start with a question

| What are you working on? | Where I’d start |
| --- | --- |
| Planning a move from vSphere | [VMware migration guide](https://thomasphall.github.io/start-here/) |
| Taking a worker offline | [Spare capacity calculator](https://thomasphall.github.io/posts/openshift-virtualization-spare-capacity/#try-the-capacity-calculator) |
| Preparing for the first production wave | [Readiness checklist and review guide](https://thomasphall.github.io/posts/openshift-virtualization-production-readiness/) |
| Comparing inference architectures | [Shared KV cache benchmark](https://thomasphall.github.io/posts/openshift-shared-kv-cache-benchmark/) |

## From my lab

- [Run an ARM64 VM on Apple silicon](https://thomasphall.github.io/posts/openshift-virtualization-on-mac/) and compare its performance with a container on the same machine.
- [Detect an unresponsive guest](https://thomasphall.github.io/posts/openshift-vm-unresponsive-alert/) and use the [manifests and recorded evidence](https://github.com/thomasphall/thomasphall.github.io/tree/main/assets/downloads/openshift-vm-unresponsive-alert) to follow the experiment.

[Speaker bio and headshot](brand/)

These are my personal notes and opinions. I write independently of Red Hat.
