# Lab Topologies: ACI Fabric and NX-OS Fabric

This lab is designed to run on two different datacenter network environments:

## 1. Cisco ACI Fabric

The Cisco Application Centric Infrastructure (ACI) fabric provides a policy-driven, automated, and scalable network architecture. In this environment, Kubernetes nodes and Cilium integrate with the ACI fabric to leverage advanced networking, security, and automation features.

![Insert ACI Fabric Topology Image Here](img/aci-topology.svg)

**OpenShift Cluster Deployment:**  
In this lab, the OpenShift cluster is deployed as virtual machines (VMs) using OpenShift Virt, running inside an existing OpenShift cluster. These VMs can be attached to either member of the vPC pair for network connectivity. For routing, BGP peering is configured exclusively with designated anchor nodes in the fabric, ensuring consistent and controlled network integration regardless of the underlying physical connections.

## 2. Cisco NX-OS Fabric

The Cisco NX-OS fabric is a traditional, programmable datacenter network built on NX-OS switches. It supports VXLAN EVPN overlays for scalable multi-tenant networking. In this environment, Kubernetes nodes and Cilium connect to the fabric using standard networking protocols and features.

![Insert NX-OS Fabric Topology Image Here](nxos-fabric-topology.png)

*Replace the image above with your NX-OS fabric topology diagram.*

---

Both environments are used in this lab to demonstrate how Cilium and Kubernetes can be integrated with modern Cisco datacenter fabrics, enabling advanced networking, security, and observability use cases.

> **Note:** You can run the lab in either environment, or compare both to understand the differences and advantages of each approach.