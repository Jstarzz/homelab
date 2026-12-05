# Homelab

My personal infrastructure for self-hosting, local AI inference, network experimentation and systems engineering. Built around repurposed hardware, virtualization and services I use myself.

This is a public architectural overview, based on the March 2026 documented baseline. The lab evolves over time; this is not a live inventory or service-health report.

## Hardware

| Device | Setup |
| --- | --- |
| Workstation | Intel Xeon E5-2697 v3 (14 cores / 28 threads), 64 GB DDR4 ECC, RTX 3080 10 GB — development, ML experiments and local inference |
| Mini PC | Compact compute node for self-hosting and lightweight services |
| Network switch | Compact Gigabit Ethernet switch connecting the lab |
| Router | Routing, DNS and network management; OpenWrt for networking experiments |

## Architecture and services

| Layer | Technologies and responsibilities |
| --- | --- |
| Compute | Proxmox VE, KVM and Ubuntu; virtual machines and LXC containers |
| Container services | Docker, Portainer and CasaOS |
| Observability | Prometheus, Node Exporter and Grafana; host metrics and dashboards |
| Networking | OpenWrt, managed Ethernet switching, QoS, DNS filtering with AdGuard Home |
| Remote access | Tailscale mesh networking rather than public port forwarding |
| Local AI | Ollama on server and GPU-equipped workstation |
| Storage | StarWind VSAN and iSCSI storage experimentation |

## Engineering projects

- **Virtualization:** separate application and monitoring workloads from physical machines using VMs and containers.
- **Observability:** collect host metrics centrally and use dashboards to inspect resource usage.
- **Networking:** experiment with virtualized routing, smart queue management, per-device traffic priority and router failover.
- **Local inference:** run language models locally and experiment with CPU and GPU execution.
- **Storage:** experiment with network block storage independently of application workloads.
- **Operations:** maintain private architecture notes, service documentation, troubleshooting records, security audits and rebuild checklists.

## Design goals

- Reuse available hardware instead of buying dedicated equipment for every service.
- Keep infrastructure understandable, observable and recoverable.
- Prefer self-hosted services and private remote access.
- Treat the lab as a practical environment for learning, not an enterprise production deployment.

## Next steps

The documented roadmap includes network segmentation and inter-VLAN firewall policies. Implementation status is not reported here.

Detailed inventories, network addresses, configuration files and security findings are intentionally kept private.
