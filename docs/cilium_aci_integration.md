# Integrating Cisco ACI and Cilium

This lab demonstrates how Cilium integrates with Cisco ACI to provide scalable, secure, and highly available networking for Kubernetes clusters.

## Key Integration Concepts

- **Centralized BGP Peering:**
  All Kubernetes nodes establish eBGP sessions with a designated pair of ACI “anchor” leaf switches. This simplifies network configuration and scales efficiently, as ACI supports thousands of BGP neighbors per leaf. 

- **Floating SVI L3Out:**  
  The ACI Floating SVI L3Out acts as the primary gateway for node-to-node and external communications. Security policies are enforced using ACI Contracts applied to Endpoint Security Groups (ESGs).
  
- **ECMP and Service Load Balancing:**  
    Cilium advertise Kubernetes services of type `LoadBalancer` to Cisco ACI using BGP. When these service IPs are advertised, ACI learns the routes and uses Equal-Cost Multi-Path (ECMP) routing to distribute incoming external traffic across multiple available Kubernetes nodes. This approach enables efficient load balancing and high availability for services, as ACI automatically spreads connections over all nodes that announce the service IP, optimizing resource usage and minimizing single points of failure.

- **Egress Traffic Design:**  
    In Kubernetes, an **Egress Gateway** (Egress GW) is a mechanism that enables pods to send outbound traffic through a designated node or set of nodes, providing a consistent source IP address for external communications. This is particularly useful for enforcing security policies, implementing network address translation (NAT), and ensuring that outbound traffic from specific pods or namespaces can be easily identified and controlled (pod identity).
    Cilium advertises these Egress IPs via BGP to Cisco ACI, allowing ACI to learn the routes and classify outbound traffic based on the originating pod or namespace. This enables ACI to apply security policies and contracts to egress flows, similar to how service IPs are handled for inbound traffic. The key difference is that, while service IPs optimize load balancing for incoming connections, Egress GW focuses on controlling and securing outbound connections from the cluster to external networks.

- **Policy Enforcement and Security:**  
  ACI contracts and ESGs provide fine-grained control over both ingress and egress traffic, allowing security policies to be mapped directly to Kubernetes namespaces or applications.

## Checking BGP Peering and Advertised Routes with Cilium CLI

To verify BGP peering status and inspect advertised routes, use the Cilium CLI

### Check BGP Peering Status

```sh
cilium -n cilium bgp peers
Node                           Local AS   Peer AS   Peer Address   Session State   Uptime     Family         Received   Advertised
cilium-ocp-hcp-1-h9xsb-j689b   65202      65002     192.168.2.43   established     1h14m58s   ipv4/unicast   0          3
                               65202      65002     192.168.2.44   established     1h14m58s   ipv4/unicast   0          3
cilium-ocp-hcp-1-h9xsb-l69t7   65202      65002     192.168.2.43   established     1h26m9s    ipv4/unicast   0          3
                               65202      65002     192.168.2.44   established     1h26m9s    ipv4/unicast   0          3
cilium-ocp-hcp-1-h9xsb-r24ck   65202      65002     192.168.2.43   established     1h2m33s    ipv4/unicast   0          3
                               65202      65002     192.168.2.44   established     1h2m34s    ipv4/unicast   0          3
```

This command lists all BGP peers, their connection state, and relevant details.

### View Advertised Routes

```sh
cilium -n cilium bgp routes
(Defaulting to `available ipv4 unicast` routes, please see help for more options)

Node                           VRouter   Prefix            NextHop   Age      Attrs
cilium-ocp-hcp-1-h9xsb-j689b   65202     192.168.2.48/32   0.0.0.0   12m16s   [{Origin: i} {Nexthop: 0.0.0.0}]
                               65202     192.168.2.49/32   0.0.0.0   1m1s     [{Origin: i} {Nexthop: 0.0.0.0}]
cilium-ocp-hcp-1-h9xsb-l69t7   65202     192.168.2.48/32   0.0.0.0   12m16s   [{Origin: i} {Nexthop: 0.0.0.0}]
                               65202     192.168.2.49/32   0.0.0.0   1m1s     [{Origin: i} {Nexthop: 0.0.0.0}]
cilium-ocp-hcp-1-h9xsb-r24ck   65202     192.168.2.48/32   0.0.0.0   12m16s   [{Origin: i} {Nexthop: 0.0.0.0}]
                               65202     192.168.2.49/32   0.0.0.0   1m1s     [{Origin: i} {Nexthop: 0.0.0.0}]
```

This displays the routes Cilium is advertising to ACI, including service and egress IPs. 
!!! note "Output May Vary in Shared Lab Environments"
    Please note that since this is a shared lab environment, you may see additional advertised IPs that have been configured by other users. The output will vary depending on current activity and timing.
  

### Understanding Advertised Subnets

The `192.168.x.x/32` prefixes correspond to **Service IPs**. These are typically allocated from a dedicated subnet (e.g., `192.168.2.0/24`) used for Kubernetes services of type `LoadBalancer`. Cilium advertises these service IPs to ACI for external access and load balancing.

### Checking the LoadBalancer IP Pool

To view the pool of IPs available for LoadBalancer services, use the following command:

```sh
oc -n cilium get lbippool
NAME         DISABLED   CONFLICTING   IPS AVAILABLE   AGE
bgp-pool-1   false      False         14              31d
```

This will display the configured IP pools, showing which subnets are used for service IP allocation and their current usage.

---

*For more details, see the [Designing Isovalent Enterprise for Cisco ACI & Nexus](https://isovalent.com/books/designing-isovalent-enterprise-for-cisco-aci-and-nexus/).*