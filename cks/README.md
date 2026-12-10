# Certified Kubernetes Security Specialist (CKS) Curriculum

## Exam Description

The **CKS** certification is designed to ensure that Kubernetes security specialists have the skills, knowledge, and competency to secure container-based applications and Kubernetes platforms during build, deployment, and runtime.  
It demonstrates proficiency in applying best practices for Kubernetes security, including cluster hardening, system and network security, supply chain security, monitoring, and incident response.

The certification is intended for Kubernetes administrators, cloud security engineers, and other IT professionals who want to validate their expertise in securing Kubernetes environments.  
More information about the exam can be found on the [Linux Foundation Training website](https://training.linuxfoundation.org/certification/certified-kubernetes-security-specialist-cks/).

## Domains & Weighting

| Domain                  | Weight |
|-------------------------|--------|
| Cluster Setup           | 15% |
| Cluster Hardening       | 15% |
| System Hardening        | 10% |
| Minimize Microservice Vulnerabilities | 20% |
| Supply Chain Security   | 20% |
| Monitoring, Logging and Runtime Security | 20% |

## Competencies

The competencies below are taken from the current curriculum PDF.

### Cluster Setup (15%)

- Use Network security policies to restrict cluster level access
- Use CIS benchmark to review the security configuration of Kubernetes components (etcd, kubelet, kubedns, kubeapi)
- Properly set up Ingress objects with TLS
- Protect node metadata and endpoints
- Verify platform binaries before deploying

### Cluster Hardening (15%)

- Use Role Based Access Controls to minimize exposure
- Exercise caution in using service accounts e.g. disable defaults, minimize permissions on newly created ones
- Restrict access to Kubernetes API
- Upgrade Kubernetes to avoid vulnerabilities

### System Hardening (10%)

- Minimize host OS footprint (reduce attack surface)
- Using least-privilege identity and access management
- Minimize external access to the network
- Appropriately use kernel hardening tools such as AppArmor, seccomp

### Minimize Microservice Vulnerabilities (20%)

- Use appropriate pod security standards
- Manage kubernetes secrets
- Understand and implement isolation techniques (multi-tenancy, sandboxed containers, etc.)
- Implement Pod-to-Pod encryption (Cilium, Istio)

### Supply Chain Security (20%)

- Minimize base image footprint
- Understand your supply chain (e.g. SBOM, CI/CD, artifact repositories)
- Secure your supply chain (permitted registries, sign and validate artifacts, etc.)
- Perform static analysis of user workloads and container images (e.g. Kubesec, KubeLinter)

### Monitoring, Logging and Runtime Security (20%)

- Perform behavioral analytics to detect malicious activities
- Detect threats within physical infrastructure, apps, networks, data, users and workloads
- Investigate and identify phases of attack and bad actors within the environment
- Ensure immutability of containers at runtime
- Use Kubernetes audit logs to monitor access

## Contributions

This curriculum is the result of a community-driven effort, with contributions from subject matter experts across the cloud native ecosystem.

### Contributors

- Brad Geesaman
- Chase Pettet
- Chen Xi
- Christopher Hanson
- Duffie Cooley
- Erick De Carty
- Hari Srinivsan
- Itay Shakury
- John Forman
- Kaizhe Huang
- Kohei Ota
- Marco Lancini
- Randy Abernethy
- Ricardo Ferreira
- Saravanan Thiyagarajan
- Yeeling Lam
