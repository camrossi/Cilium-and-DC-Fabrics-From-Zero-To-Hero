# Overview

# Lab Overview: Kubernetes, Cilium, Cisco ACI & NX-OS Integration

Welcome to this hands-on lab! In this guided experience, you will learn how to deploy, secure, and monitor modern applications in a Kubernetes environment, leveraging advanced networking and security features from Cilium, Cisco ACI, and NX-OS VXLAN EVPN fabrics.

## Lab Tracks: ACI vs. NX-OS VXLAN EVPN

This lab is structured into two parallel tracks: one for Cisco ACI and one for Cisco NX-OS VXLAN EVPN. Both tracks cover identical Kubernetes and Cilium workflows; the only difference is the datacenter fabric configuration. You should choose the track that matches your environment or interests: ACI or NX-OS—and follow the corresponding steps for fabric integration.

## What You'll Learn

1. **Kubernetes Fundamentals**
     - Grasp the core concepts of Kubernetes: clusters, nodes, pods, services, deployments, namespaces, and more.
     - Explore how Kubernetes orchestrates containerized workloads and manages application lifecycles.

- **Cilium Integration with Cisco ACI & NX-OS VXLAN EVPN**
      - Understand how Cilium, a powerful eBPF-based CNI, interoperates with Cisco ACI and NX-OS fabrics.
      - Learn about the use of eBGP for dynamic routing: all Kubernetes nodes peer with a pair of anchor leaf switches, enabling seamless integration with the datacenter fabric.

- **Application Deployment in Kubernetes**
    - Deploy a sample application using Kubernetes manifests.

- **Securing and Monitoring Application Policies**
    - Implement Cilium network policies to enforce security.
    - Monitor policy enforcement and application traffic using Isovalent Timescape observability tool.

- **Exposing Applications to External Clients**
    - Learn how to expose Kubernetes services to clients outside the cluster using LoadBalancer services and eBGP.

- **Securing Connectivity with ACI/NX-OS**
    - Use Cisco ACI or NX-OS features to secure connectivity to exposed services.

- **Egress Gateways and Pod Identity Preservation**
    - Configure egress gateways to ensure pod-initiated traffic preserves pod identity as it leaves the cluster.
    - Explore use cases for compliance, auditing, and security.

- **Monitoring Application Health with Nexus Dashboard Insights (NDI)**
    - Use Cisco NDI to monitor application health and network performance from a datacenter perspective.
    - Gain visibility into flows, anomalies, and performance metrics for your Kubernetes workloads.

---

By the end of this lab, you will have a practical understanding of how to:
- Deploy and manage applications in Kubernetes
- Integrate Cilium with Cisco datacenter fabrics
- Secure, expose, and monitor your workloads using enterprise-grade tools

This lab is designed for network engineers, cloud architects, and anyone interested in modern datacenter networking and security. Let's get started!