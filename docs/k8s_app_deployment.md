# Deploying the Cilium StarWars Demo Application

## Overview

This lab guide will walk you through deploying the Cilium StarWars demo application on Kubernetes. This demo showcases Cilium's network policy enforcement capabilities using a Star Wars-themed microservices application.

The demo consists of three microservices:
- **deathstar**: An HTTP webservice running on port 80 (Empire's landing service)
- **tiefighter**: A client pod representing an Empire ship
- **xwing**: A client pod representing an Alliance ship

## Application Architecture

```
┌─────────────┐    ┌──────────────┐    ┌─────────────┐
│  tiefighter │    │    xwing     │    │             │
│ (org=empire)│    │(org=alliance)│    │             │
└──────┬──────┘    └──────┬───────┘    │             │
       │                  │            │  deathstar  │
       │                  │            │ (org=empire)│
       └──────────┬───────┘            │ (port 80)   │
                  │                    │             │
                  └────────────────────┘             │
                                       └─────────────┘
```

## Step 1: Deploy the Demo Application

### 1.1 Deploy the Application

First, let's deploy the StarWars demo application:

```bash
oc create -f ./http-sw-app.yaml
```

**Expected output:**
```
service/deathstar created
deployment.apps/deathstar created
pod/tiefighter created
pod/xwing created
```

### 1.2 Verify the Deployment

Check that all pods and services are running:

```bash
oc get pods,svc
```

**Expected output:**
```
NAME                             READY   STATUS    RESTARTS   AGE
pod/deathstar-6fb5694d48-5hmds   1/1     Running   0          107s
pod/deathstar-6fb5694d48-fhf65   1/1     Running   0          107s
pod/tiefighter                   1/1     Running   0          107s
pod/xwing                        1/1     Running   0          107s

NAME                 TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   AGE
service/deathstar    ClusterIP   10.96.110.8     <none>        80/TCP    107s
service/kubernetes   ClusterIP   10.96.0.1       <none>        443/TCP   3m53s
```

**Understanding the output:**
- **deathstar**: Two replica pods providing the landing service
- **tiefighter**: Single pod representing an Empire ship
- **xwing**: Single pod representing an Alliance ship
- **deathstar service**: ClusterIP service load-balancing traffic to deathstar pods

### 1.3 Inspect Cilium Endpoints

Check how Cilium sees these pods as endpoints:

```bash
# Get the Cilium pod name
oc -n kube-system get pods -l k8s-app=cilium

# List endpoints (replace cilium-xxxxx with actual pod name)
oc -n kube-system exec cilium-xxxxx -- cilium-dbg endpoint list
```

**Example output:**
```
ENDPOINT   POLICY (ingress)   POLICY (egress)   IDENTITY   LABELS                    IPv4         STATUS
232        Disabled           Disabled          16530      k8s:class=deathstar       10.0.0.147   ready
                                                           k8s:org=empire
1673       Disabled           Disabled          31028      k8s:class=tiefighter      10.0.0.112   ready
                                                           k8s:org=empire
3184       Disabled           Disabled          22654      k8s:class=xwing           10.0.0.30    ready
                                                           k8s:org=alliance
```

**Key observations:**
- All endpoints have policy enforcement **Disabled** (no policies applied yet)
- Each pod has distinct labels that we'll use for policy enforcement
- Cilium assigns unique identities to each pod based on their labels

## Step 2: Test Initial Access (No Policies)

### 2.1 Test Landing Requests

Before applying any policies, both Empire and Alliance ships can request landing:

```bash
# Test from tiefighter (Empire ship)
oc exec tiefighter -- curl -s -XPOST deathstar.default.svc.cluster.local/v1/request-landing
```

**Expected output:**
```
Ship landed
```

```bash
# Test from xwing (Alliance ship)
oc exec xwing -- curl -s -XPOST deathstar.default.svc.cluster.local/v1/request-landing
```

**Expected output:**
```
Ship landed
```

## Conclusion

You have successfully deployed the Cilium StarWars demo application and verified connectivity between all pods. At this stage, there are no network policies in place, so all traffic is allowed.

In the next lab, we will explore how to secure our applications using Kubernetes NetworkPolicies and see how Cilium enforces these policies to control pod-to-pod communication.