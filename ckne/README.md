# Certified Kubernetes Network Engineer (CKNE) Curriculum

## Exam Description

The **CKNE** certification is designed to validate a candidate’s ability to design, secure, and troubleshoot networking across production Kubernetes clusters.  
It demonstrates proficiency in CNI plugins and IP address management, service networking and DNS, advanced traffic management, network security and policy, and network observability.

The certification is intended for platform engineers, SREs, and other IT professionals who run Kubernetes networking in production. It assumes CKA-level Kubernetes administration skills.  
More information about the exam can be found on the [Linux Foundation Training website](https://training.linuxfoundation.org/certification/certified-kubernetes-network-engineer-ckne/).

## Domains & Weighting

| Domain                      | Weight |
|-----------------------------|--------|
| Core Infrastructure and CNI | 15%    |
| Service Networking and DNS  | 25%    |
| Advanced Traffic Management | 20%    |
| Network Security and Policy | 25%    |
| Observability               | 15%    |

## Competencies

The competencies below are taken from the current curriculum PDF.

### Core Infrastructure and CNI (15%)

- Installing and Configuring CNI Plugins
- Managing IPAM and Pod CIDR Allocation
- Using Linux Tools (iptables, ip, tcpdump) for Packet-level Issues
- Troubleshooting Pod Connectivity (DNS, pod-to-pod)
- Configuring Multi-interface Pods

### Service Networking and DNS (25%)

- Configuring L4 Services
- Understanding kube-proxy and CNI Alternatives
- Customizing coreDNS for Services
- Troubleshooting Service Network Traffic
- Configuring Pod Endpoint Availability
- Managing Traffic with the Gateway API (Gateway, HTTPRoutes)

### Advanced Traffic Management (20%)

- Optimizing LLM Traffic
- Implementing Routing to Expose Networks
- Configuring Egress Gateways for Cluster Exit Traffic
- Implementing Cross Cluster Service Discovery and Load Balancing

### Network Security and Policy (25%)

- Securing Traffic with Network Policies
- Implementing Node and Pod Level Encryption
- Managing TLS Certificates for Gateway API
- Implementing Pod-level Authentication and Authorization

### Observability (15%)

- Analyzing Network Health Using Metrics
- Troubleshooting End-to-End Network Performance with Tracing
- Auditing Traffic with Logs

## Contributions

This curriculum is the result of a community-driven effort, with contributions from subject matter experts across the cloud native ecosystem.
