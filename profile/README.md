# Blue View

**Enterprise HPC, AI and cloud infrastructure lab:** a three-node Proxmox VE cluster on a 100GbE Cisco Nexus fabric, built
and documented as a datacenter network engineering portfolio.

- **Datacenter routing:** eBGP between Kubernetes and a Nexus 9300 in a dedicated VRF (RFC 7938 model)
- **Kubernetes networking:** Cilium native routing, kube-proxy replacement, LoadBalancer IPs over BGP with ECMP
- **Next:** GitOps-driven network changes, VXLAN BGP EVPN, RoCEv2 lossless Ethernet
- **Discipline:** every design decision recorded as an ADR with its source

## Repositories

| Repo | What it holds | Phase |
| --- | --- | --- |
| [architecture](https://github.com/blue-view-lab/architecture) | Master Design Package, ADRs, diagrams, shared values, roadmap | All |
| [fabric](https://github.com/blue-view-lab/fabric) | nx-01 configuration, NetBox, Ansible, EVPN lab | 3–5, 7 |
| [kubernetes](https://github.com/blue-view-lab/kubernetes) | Cluster bootstrap, Cilium BGP and LB IPAM, apps | 3–5, 7 |
| [proxmox](https://github.com/blue-view-lab/proxmox) | VM templates and build scripts | 2–3 |

Further repositories (observability, security, hpc, ai-gpu, storage) are added as their phases start.
See the [roadmap](https://github.com/blue-view-lab/architecture/blob/main/roadmap.md).
