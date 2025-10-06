# Exposing Kubernetes Services with Type LoadBalancer and Cilium

## Introduction: Kubernetes Services of Type LoadBalancer

Kubernetes Services of type `LoadBalancer` are designed to expose applications running in your cluster to external clients. When you create a Service of type `LoadBalancer`, Kubernetes will provision an external IP address and configure the necessary routing so that traffic from outside the cluster can reach your application pods. This is commonly used for web applications, APIs, and any workload that needs to be accessible from outside the cluster.

Traditionally, cloud providers (like AWS, Azure, GCP) automatically provision external load balancers for these services. In on-premises or bare-metal environments, solutions like Cilium can provide this functionality using advanced networking features.

## CiliumLoadBalancerIPPool: Managing External IPs with Cilium

Cilium introduces the concept of a `CiliumLoadBalancerIPPool`, which allows cluster operators to define pools of IP addresses that can be assigned to LoadBalancer services. This is especially useful in environments where you want to control which IPs are used and how they are advertised to the network (e.g., via BGP).

Let's inspect the existing IP pool configuration:

```bash
kubectl get ciliumlbippool
```

**Example output:**
```
NAME         AGE
default-pool 2d
```

To see the details of the pool:

```bash
kubectl describe ciliumlbippool default-pool
```

**Example output:**
```
Name:         default-pool
Namespace:    default
Labels:       <none>
Annotations:  <none>
API Version:  cilium.io/v2alpha1
Kind:         CiliumLoadBalancerIPPool
Spec:
  Addresses:
    10.0.240.10 - 10.0.240.20
  ...
```

This pool defines a range of IPs that Cilium can use for LoadBalancer services.

## Patching the Deathstar Service to Type LoadBalancer

Let's update the `deathstar` service to use type `LoadBalancer` so it gets an external IP from the pool.

```bash
kubectl patch svc deathstar -p '{"spec": {"type": "LoadBalancer"}}'
```

**Check the service status:**

```bash
kubectl get svc deathstar
```

**Example output:**
```
NAME       TYPE           CLUSTER-IP      EXTERNAL-IP     PORT(S)        AGE
deathstar  LoadBalancer   10.96.110.8     10.0.240.10     80:31234/TCP   1h
```

The `EXTERNAL-IP` column now shows an IP from the configured pool.

## Cilium Advertising the LoadBalancer IP over BGP

Cilium can advertise these external IPs to your datacenter network using BGP, making the service reachable from outside the cluster. To verify BGP advertisement:

```bash
kubectl -n kube-system exec -it <cilium-pod> -- cilium-dbg bgp status
```

**Example output:**
```
BGP Peers:
- 192.168.100.1 (Established)
Advertised Routes:
- 10.0.240.10/32
```

This confirms that Cilium is advertising the LoadBalancer IP to your network peers, allowing external clients to reach the service via the advertised IP.

## Verifying LoadBalancer IP Advertisement on ACI and NX-OS

After confirming BGP advertisement from Cilium, you can verify that the LoadBalancer IP is present in your network fabric routing tables.
Connect to one of your ACI or NX-OS Switches (depening on which track you are following)

Use the following CLI command on a leaf switch:

```bash
show ip route 10.0.240.10
```

**Example output:**
```
IP Route Table for VRF "default":
10.0.240.10/32, ubest/mbest: 1/0
    *via 192.168.100.2, Eth1/1, [BGP], [metric 0], tag 0
```

This confirms that the LoadBalancer IP is being learned via BGP.

## Key Takeaways

- Kubernetes Services of type `LoadBalancer` enable external access to cluster workloads.
- Cilium's `CiliumLoadBalancerIPPool` provides granular control over external IP assignment.
- BGP integration with Cilium ensures LoadBalancer IPs are advertised to the datacenter network.
- Verification steps on both Kubernetes and network fabric confirm successful exposure and routing.
- This method is well-suited for environments requiring advanced networking and IP management.

With this setup, you have:
- Exposed the `deathstar` service externally using Kubernetes LoadBalancer type
- Leveraged Cilium's IP pool management for controlled IP assignment
- Verified BGP advertisement for seamless datacenter integration

This approach is ideal for on-premises, hybrid, or advanced networking environments where you need full control over service exposure and routing.

## Next Steps

In the next lab, we will attempt to access the exposed application and secure it using standard networking security policies. This will demonstrate how to control access and protect your services in a Kubernetes environment directly from the network 

!!! Note "This approach can be used alone or in combination with Kubernetes NetworkPolicies, providing dual-layer enforcement. By leveraging both Cilium's advanced networking features and native Kubernetes policies, you can achieve robust security and fine-grained control over traffic to your exposed services."