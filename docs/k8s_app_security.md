# Securing Your Kubernetes Application with Cilium

In this section, you'll learn how to secure your Kubernetes application using Cilium's powerful network policies. We'll walk through practical steps to restrict access between pods, enforce least-privilege connectivity, and gain visibility into application traffic. By the end of this lab, you'll understand how to apply both L3/L4 and L7 policies to protect your services and APIs from unauthorized access.

## 2 Maintenance API

Both ships can also access maintenance APIs (which shouldn't be allowed):

```bash
oc exec tiefighter -- curl -s -XPUT deathstar.default.svc.cluster.local/v1/exhaust-port
```

**Expected output:**
```
Panic: deathstar exploded

goroutine 1 [running]:
main.HandleGarbage(0x2080c3f50, 0x2, 0x4, 0x425c0, 0x5, 0xa)
...
```

**Problem:** Without policies, any pod can access any service and any API endpoint!

## Step 2.1: Visualize Application Flows with Timescape UI

Cilium includes Timescape, a powerful observability platform for Kubernetes networking. Timescape UI provides a graphical interface to view real-time network flows, policy decisions, and service connectivity.

### What is Timescape UI?

Timescape UI is a web-based dashboard that lets you:
- Visualize traffic between pods and services
- See which flows are allowed or denied by network policies
- Filter flows by namespace, pod, labels, or verdict
- Troubleshoot connectivity issues interactively

### How to Access Timescape UI

Timescape UI is already installed and accessible at: [http://timescape.apps.cilium-ocp-hcp-1.cam.ciscolabs.com](http://timescape.apps.cilium-ocp-hcp-1.cam.ciscolabs.com). Simply open this URL in your browser to start exploring real-time network flows and policy decisions.

### Example Screenshots

_Insert Images Here_

### Tips

- To view relevant flows, first select the **Cluster XXX** in the Timescape UI.
- Then, choose the **Namespaces** named `cl-pod-X` (where `X` matches the pod you are working with) to filter traffic for your application.
- Click on individual flows for detailed information about source, destination, protocol, and policy enforcement.

With Timescape UI, you gain instant visibility into how Cilium policies affect your application traffic.

_Insert Images Here_

## Step 2.2: Near Real-Time Flow Updates in Timescape UI

Timescape UI updates network flow information in near real-time, allowing you to instantly observe changes as new traffic occurs in your cluster.

### Generate More Traffic

To see new flows appear in the UI, run these example commands from different pods:

```bash
# Empire ship requests landing (allowed)
oc exec tiefighter -- curl -s -XPOST deathstar.default.svc.cluster.local/v1/request-landing

# Alliance ship attempts landing (should be blocked)
oc exec xwing -- curl -s -XPOST deathstar.default.svc.cluster.local/v1/request-landing

# Empire ship tries maintenance API (should be blocked after L7 policy)
oc exec tiefighter -- curl -s -XPUT deathstar.default.svc.cluster.local/v1/exhaust-port
```

### Observe in Timescape UI

- After running these commands, switch to the Timescape UI.
- You will see new flows corresponding to each request appear almost immediately.
- The UI will show verdicts (allowed/denied), source/destination pods, and details about each flow.

This instant feedback helps you validate policy enforcement and troubleshoot connectivity issues efficiently.


## Step 3: Apply L3/L4 Network Policy

### 3.1 Understanding the L3/L4 Policy

Let's create a policy that only allows Empire ships to access the deathstar:

```yaml
apiVersion: "cilium.io/v2"
kind: CiliumNetworkPolicy
metadata:
  name: "rule1"
spec:
  description: "L3-L4 policy to restrict deathstar access to empire ships only"
  endpointSelector:
    matchLabels:
      org: empire
      class: deathstar
  ingress:
  - fromEndpoints:
    - matchLabels:
        org: empire
    toPorts:
    - ports:
      - port: "80"
        protocol: TCP
```

**Policy explanation:**
- **endpointSelector**: Applies to pods with labels `org=empire` and `class=deathstar`
- **fromEndpoints**: Only allows traffic from pods with label `org=empire`
- **toPorts**: Restricts access to TCP port 80

### 3.2 Apply the L3/L4 Policy

```bash
oc create -f https://raw.githubusercontent.com/cilium/cilium/1.18.2/examples/minikube/sw_l3_l4_policy.yaml
```

**Expected output:**
```
ciliumnetworkpolicy.cilium.io/rule1 created
```

### 3.3 Test the L3/L4 Policy

Now test access from both ships:

```bash
# Test from tiefighter (Empire ship) - should work
oc exec tiefighter -- curl -s -XPOST deathstar.default.svc.cluster.local/v1/request-landing
```

**Expected output:**
```
Ship landed
```

```bash
# Test from xwing (Alliance ship) - should be blocked
oc exec xwing -- curl -s -XPOST deathstar.default.svc.cluster.local/v1/request-landing
```

**Expected result:** The command will hang and timeout (press Ctrl+C to cancel).

### 3.4 Inspect Policy Enforcement

Check that policy enforcement is now enabled:

```bash
oc -n kube-system exec cilium-xxxxx -- cilium-dbg endpoint list
```

**Look for:** `POLICY (ingress)` should show `Enabled` for deathstar pods.

### 3.5 View Policy Enforcement in Timescape UI

After applying the policy, open the Timescape UI and filter for flows to the deathstar service. You should see that requests from Alliance ships are now denied, while Empire ships are allowed. This visual confirmation helps you verify that the policy is working as intended.

_Insert Images Here_


## Step 4: Apply L7 HTTP-Aware Policy

### 4.1 Problem with L3/L4 Policy

The current policy allows Empire ships full access to all APIs. Test the maintenance API:

```bash
oc exec tiefighter -- curl -s -XPUT deathstar.default.svc.cluster.local/v1/exhaust-port
```

**Result:** Still explodes the deathstar! We need more granular control.

### 4.2 Understanding L7 Policy

L7 policies can restrict access to specific HTTP methods and paths:

```yaml
apiVersion: "cilium.io/v2"
kind: CiliumNetworkPolicy
metadata:
  name: "rule1"
spec:
  description: "L7 policy to restrict access to specific HTTP call"
  endpointSelector:
    matchLabels:
      org: empire
      class: deathstar
  ingress:
  - fromEndpoints:
    - matchLabels:
        org: empire
    toPorts:
    - ports:
      - port: "80"
        protocol: TCP
      rules:
        http:
        - method: "POST"
          path: "/v1/request-landing"
```

**Key addition:** The `rules.http` section specifies only POST requests to `/v1/request-landing` are allowed.

### 4.3 Apply the L7 Policy

```bash
oc apply -f https://raw.githubusercontent.com/cilium/cilium/1.18.2/examples/minikube/sw_l3_l4_l7_policy.yaml
```

**Expected output:**
```
ciliumnetworkpolicy.cilium.io/rule1 configured
```

### 4.4 Test the L7 Policy

```bash
# Test allowed request (POST to /v1/request-landing)
oc exec tiefighter -- curl -s -XPOST deathstar.default.svc.cluster.local/v1/request-landing
```

**Expected output:**
```
Ship landed
```

```bash
# Test blocked request (PUT to /v1/exhaust-port)
oc exec tiefighter -- curl -s -XPUT deathstar.default.svc.cluster.local/v1/exhaust-port
```

**Expected output:**
```
Access denied
```

```bash
# Alliance ships still blocked
oc exec xwing -- curl -s -XPOST deathstar.default.svc.cluster.local/v1/request-landing
```

**Expected result:** Command hangs and times out.

## Step 5: Monitor HTTP Traffic
### 5.1 Live HTTP Monitoring with Timescape UI

Monitor HTTP requests in real-time using Timescape UI:

- Open the Timescape UI in your browser: [http://timescape.apps.cilium-ocp-hcp-1.cam.ciscolabs.com](http://timescape.apps.cilium-ocp-hcp-1.cam.ciscolabs.com)
- Filter flows by namespace and pod to focus on your application traffic.
- Select HTTP flows to view details such as method, path, verdict (allowed/denied), and response code.

### 5.2 Generate Traffic and Observe

In another terminal, generate some traffic:

```bash
# Allowed request
oc exec tiefighter -- curl -s -XPOST deathstar.default.svc.cluster.local/v1/request-landing

# Denied request
oc exec tiefighter -- curl -s -XPUT deathstar.default.svc.cluster.local/v1/exhaust-port
```

**In Timescape UI you will see:**
- Allowed POST requests to `/v1/request-landing` with verdict "Forwarded" and response code 200.
- Denied PUT requests to `/v1/exhaust-port` with verdict "Denied" and response code 403.

Use Timescape UI to visually confirm HTTP policy enforcement and troubleshoot issues in real-time.


## Step 7: Lab Cleanup

!!! warning "If you skip this steps the rest of the lab will not work"

### 7.1 Remove the Network Policy

```bash
oc delete cnp rule1
```


## Key Takeaways

1. **Identity-Based Security**: Cilium uses pod labels for security policies, not IP addresses
2. **Layered Security**: L3/L4 policies control connectivity, L7 policies control application behavior
3. **Zero-Trust Networking**: By default, implement least-privilege access
4. **Observability**: Cilium provides rich monitoring of policy enforcement
5. **Flexibility**: Policies can be as simple or complex as needed
