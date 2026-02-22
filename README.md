# HPC Fabric Playbook (RoCE / InfiniBand / Topologies)

A hands-on portfolio for **AI/HPC data-center networking** focusing on:
- **RDMA over Converged Ethernet (RoCEv2)**
- **InfiniBand (IB)**
- **HPC fabric topologies** (Clos/Fat-tree/Dragonfly+, multi-rail)
- **Collective communication** (NCCL AllReduce patterns)
- **Production troubleshooting** (PFC storms, ECN, congestion, GPU util drop)

## What you'll find
- Fundamentals (10–20% high-leverage concepts)
- Reproducible labs with failure injection + verification
- Topology design templates (interview-ready)
- Troubleshooting playbooks (production-style)
- Small tools/scripts for counters + packet analysis

## Principles
- Focus on **traffic patterns** (AllReduce/in-cast) rather than generic networking
- Every lab includes: **symptoms → root cause → fix → verification**
- Prefer **official docs + measurable results** (counters, latency, throughput)

