# 🚫 Kubernetes Taints & Tolerations — Deep Dive

> **Lab Series:** Advanced Features & Configs → 05 Taints & Tolerations    
> **Difficulty:** Intermediate    
> **Estimated Time:** 35–50 minutes    
> **Focus:** Understand how taints repel pods from nodes, how tolerations let specific pods bypass those restrictions, and when to use each effect

---

## 📌 Table of Contents

1. [Why Taints & Tolerations Exist](#why-taints--tolerations-exist)
2. [The Mental Model — Bouncers and VIP Passes](#the-mental-model--bouncers-and-vip-passes)
3. [How It Works — The Scheduling Decision](#how-it-works--the-scheduling-decision)
4. [Taint Effects — The Three Rules](#taint-effects--the-three-rules)
5. [Manifest Breakdown — Field by Field](#manifest-breakdown--field-by-field)
6. [Hands-On Lab](#hands-on-lab)
7. [Taints vs Node Affinity — Know the Difference](#taints-vs-node-affinity--know-the-difference)
8. [Real-World Use Cases](#real-world-use-cases)
9. [Interview Q&A — Straight to the Point](#interview-qa--straight-to-the-point)
10. [Common Mistakes & Gotchas](#common-mistakes--gotchas)

---

## Why Taints & Tolerations Exist

By default, the Kubernetes scheduler places pods on any available node with enough CPU and memory. That works fine until you have nodes that should not run general workloads — nodes with GPUs, nodes reserved for system components, nodes with special hardware, or nodes under maintenance.

Taints solve this: **a taint on a node repels pods from being scheduled there**, unless a pod explicitly says it can tolerate that taint.

| Scenario | Without Taints | With Taints |
|---|---|---|
| GPU node gets general web pods | ✅ Scheduler places anything there | ❌ NoSchedule taint blocks them |
| Node under maintenance receives new pods | ✅ Scheduler keeps scheduling | ❌ NoSchedule taint stops new pods |
| Existing pods stay on a degraded node | ✅ They stay regardless | ❌ NoExecute taint evicts them |
| Dedicated node for monitoring stack | ✅ Anyone can land there | ❌ Taint reserves it for toleration holders |
| System pods on control-plane | ✅ Users could schedule there | ❌ Control-plane taint prevents it |

> 💡 **The Rule:** Taints repel. Tolerations permit. A pod without the right toleration is blocked from (or evicted from) a tainted node. A pod with the toleration is *allowed* — but not *forced*. For forcing placement, combine with **Node Affinity**.

---

## The Mental Model — Bouncers and VIP Passes

Think of a tainted node as a club with a bouncer:

```
┌─────────────────────────────────────────────────────────┐
│                   Tainted Node                          │
│                 (gpu=true:NoSchedule)                   │
│                                                         │
│   BOUNCER: "No entry unless you have the VIP pass"      │
│                                                         │
│   ❌ General Pod    → Blocked at the door               │
│   ❌ Web App Pod    → Blocked at the door               │
│   ✅ GPU Pod        → Has toleration, gets in           │
└─────────────────────────────────────────────────────────┘
```

The toleration is the VIP pass. It doesn't guarantee entry to *this* club — the scheduler still picks the final node — but it removes the block.

---

## How It Works — The Scheduling Decision

When the scheduler evaluates a node for a pod, it checks every taint on that node against the pod's tolerations:

```
┌──────────────────────────────────────────────────────────┐
│               Scheduler: Can pod go to node?             │
│                                                          │
│  For each taint on the node:                             │
│    Does the pod have a matching toleration?              │
│        YES → Taint is satisfied, check the next one      │
│        NO  → Apply the taint effect                      │
│                                                          │
│  NoSchedule   → Do not schedule pod here                 │
│  PreferNoSchedule → Try to avoid, but allow if necessary │
│  NoExecute    → Do not schedule + evict existing pods    │
└──────────────────────────────────────────────────────────┘
```

A pod tolerates a taint when the toleration's `key`, `operator`, `value`, and `effect` all match the taint on the node.

```
kubectl apply -f pod-with-toleration.yml
        │
        ▼
┌───────────────┐
│  API Server   │  ← Stores pod spec in etcd
└───────┬───────┘
        │
        ▼
┌────────────────────┐
│   Scheduler        │  ← Reads node taints, reads pod tolerations
│                    │    Checks each taint against each toleration
└───────┬────────────┘
        │  ← Pod tolerates all taints on the node?
        ▼
┌────────────────────┐
│  Kubelet (node)    │  ← Pulls image, starts container
└────────────────────┘
```

---

## Taint Effects — The Three Rules

The `effect` field on a taint defines what happens to pods that don't have a matching toleration.

| Effect | New Pods | Existing Pods |
|---|---|---|
| `NoSchedule` | ❌ Not scheduled on this node | ✅ Already-running pods are unaffected |
| `PreferNoSchedule` | ⚠️ Avoided if possible, scheduled here if no other node fits | ✅ Already-running pods are unaffected |
| `NoExecute` | ❌ Not scheduled on this node | ❌ Evicted from the node (unless they tolerate it) |

```
Node Taint: gpu=true:NoSchedule
─────────────────────────────────────────────────────────
  Existing pods:   ✅ keep running (not affected)
  New pods without toleration:  ❌ blocked from scheduling here

Node Taint: gpu=true:NoExecute
─────────────────────────────────────────────────────────
  Existing pods without toleration:  ❌ evicted
  New pods without toleration:       ❌ blocked
  Pods with matching toleration:     ✅ allowed (and can set a grace period)
```

> ⚠️ **Key Insight:** `NoSchedule` only affects future scheduling. If you add a `NoSchedule` taint to a node that already has running pods, those pods are **not** evicted — they keep running. Use `NoExecute` if you need to drain existing pods.

---

## Manifest Breakdown — Field by Field

### Adding a Taint to a Node (imperative)

```bash
# Syntax
kubectl taint nodes <node-name> <key>=<value>:<effect>

# Example — mark a node for GPU workloads only
kubectl taint nodes node1 gpu=true:NoSchedule

# Example — mark a node as under maintenance (evicts existing pods)
kubectl taint nodes node1 maintenance=true:NoExecute

# Remove a taint (append a minus sign)
kubectl taint nodes node1 gpu=true:NoSchedule-
```

### Pod with a Toleration

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: gpu-workload
  namespace: ml-team
spec:
  tolerations:                      # List of taints this pod can tolerate
    - key: "gpu"                    # Must match the taint key on the node
      operator: "Equal"             # "Equal" checks key+value; "Exists" checks key only
      value: "true"                 # Must match the taint value (only for "Equal")
      effect: "NoSchedule"          # Must match the taint effect on the node

  containers:
    - name: gpu-app
      image: nvidia/cuda:12.0-base
```

### Every Toleration Field Explained

| Field | Required | Purpose |
|---|---|---|
| `key` | ✅ | The taint key to match. Omit entirely (with `operator: Exists`) to match all keys |
| `operator` | ✅ | `Equal` → matches key + value. `Exists` → matches key regardless of value |
| `value` | ❌ | Required when `operator: Equal`. Must exactly match the taint's value |
| `effect` | ❌ | The specific taint effect to match. If omitted, matches all effects for that key |
| `tolerationSeconds` | ❌ | Only valid with `NoExecute`. How long (seconds) the pod stays before eviction |

### Toleration Operators Explained

```yaml
# Match exact key=value pair
- key: "gpu"
  operator: "Equal"
  value: "true"
  effect: "NoSchedule"

# Match any node with key "gpu" regardless of value
- key: "gpu"
  operator: "Exists"
  effect: "NoSchedule"

# Match ALL taints on any node (tolerates everything)
- operator: "Exists"
```

> ⚠️ **The bare `Exists` toleration** (no key, no effect) makes a pod tolerate every taint on every node. Only system-critical pods like DaemonSets should use this.

### `tolerationSeconds` with NoExecute

```yaml
tolerations:
  - key: "maintenance"
    operator: "Equal"
    value: "true"
    effect: "NoExecute"
    tolerationSeconds: 300    # Pod stays on the node for 300 seconds, then gets evicted
                              # Omit this field to never evict
```

---

## Hands-On Lab

### Prerequisites
- A running Kubernetes cluster with at least one worker node (Minikube with multiple nodes, Kind with extra nodes, or a managed cluster)
- `kubectl` configured and pointing to the right cluster (`kubectl cluster-info` to verify)

---

### Step 1 — Inspect Current Node Taints

```bash
# List all nodes
kubectl get nodes

# Check taints on all nodes
kubectl describe nodes | grep -A5 "Taints:"
```
<img width="683" height="123" alt="image" src="https://github.com/user-attachments/assets/8c5140a7-c187-4dd6-aae7-d59128a0ec8a" />

<img width="807" height="534" alt="image" src="https://github.com/user-attachments/assets/a507095e-f531-46de-af62-4057372449af" />


You'll see something like this on a control-plane node:
```
Taints: node-role.kubernetes.io/control-plane:NoSchedule
```
This is the built-in taint that prevents user pods from landing on the control plane.

---

### Step 2 — Add a Taint to a Worker Node

```bash
# Pick a worker node name from Step 1
kubectl taint nodes <worker-node-name> gpu=true:NoSchedule

# Verify the taint was applied
kubectl describe node <worker-node-name> | grep Taints
```

Expected output:
```
Taints: gpu=true:NoSchedule
```
<img width="952" height="42" alt="image" src="https://github.com/user-attachments/assets/f7b532d8-616c-457a-8979-db65a085cf7e" />

<img width="789" height="534" alt="image" src="https://github.com/user-attachments/assets/2d08c1cf-3702-48ba-b1ea-d9b80bd41ef6" />

---

### Step 3 — Deploy a Pod Without a Toleration

Apply a plain pod and watch it get blocked from the tainted node:

```bash
kubectl apply -f pod-no-toleration.yml
kubectl get pods -o wide -w
```
<img width="748" height="41" alt="image" src="https://github.com/user-attachments/assets/30ecc8e3-adbe-4198-9a20-028375cdefbd" />

<img width="748" height="60" alt="image" src="https://github.com/user-attachments/assets/93b3ae4d-98dc-471b-a6c3-bd5b5f3b937c" />

The pod will schedule on a different (untainted) node. If the only available node is tainted, the pod will stay `Pending`.

```bash
# If the pod is Pending, describe it to see the scheduling failure
kubectl describe pod <pod-name>
```
<img width="994" height="420" alt="image" src="https://github.com/user-attachments/assets/7bb5979f-e40f-4367-9a43-862096c82473" />

You'll see an event like:
```
Warning  FailedScheduling  ...  0/1 nodes are available: 1 node(s) had untolerated taint {gpu: true}
```
<img width="1268" height="310" alt="image" src="https://github.com/user-attachments/assets/fd06a907-3d11-4e0d-8006-3ae593de7561" /> </br>

```bash
# Remove taint from any one of the node, and see pod in schedule on available node
kubectl taint nodes <pod-name> gpu=true:NoSchedule- 
```
<img width="708" height="85" alt="image" src="https://github.com/user-attachments/assets/546e3a01-23d5-4dad-9043-3b82133a6782" />

---

### Step 4 — Deploy a Pod With the Correct Toleration

```bash
kubectl apply -f pod-with-toleration.yml
kubectl get pods -o wide
```
<img width="767" height="43" alt="image" src="https://github.com/user-attachments/assets/d9ac46eb-5e1e-49cb-b43f-f965d2c14154" />

<img width="1269" height="101" alt="image" src="https://github.com/user-attachments/assets/d78c012f-d62f-4615-ae22-8c2cd0745320" />

This pod tolerates `gpu=true:NoSchedule`, so the scheduler is allowed to place it on the tainted node.

> 💡 **Important:** The toleration doesn't force the pod onto the tainted node — it just removes the block. The scheduler may still pick a different node. Add a `nodeSelector` or `nodeAffinity` if you need guaranteed placement.

---

### Step 5 — Test NoExecute (Eviction)

```bash
# First, deploy a pod and confirm it's running on the worker node
kubectl apply -f pod-no-toleration.yml
kubectl get pods -o wide  # note which node it's on

# Now add a NoExecute taint to that node
kubectl taint nodes <worker-node-name> maintenance=true:NoExecute

# Watch the pod get evicted
kubectl get pods -w
```
<img width="667" height="80" alt="image" src="https://github.com/user-attachments/assets/5e4b8374-7099-40c4-8c6f-1bc3d9bb67f8" />    
<img width="1041" height="43" alt="image" src="https://github.com/user-attachments/assets/2fa71149-738c-4aae-bb06-9efa08b0d38d" />    
<img width="643" height="84" alt="image" src="https://github.com/user-attachments/assets/642bd91d-fa91-469e-a165-902828fb077d" />

The pod moves to `Terminating` and is rescheduled on another available node (if one exists).

```bash
# Clean up the NoExecute taint
kubectl taint nodes <worker-node-name> maintenance=true:NoExecute-
```
<img width="1035" height="46" alt="image" src="https://github.com/user-attachments/assets/58d7b36f-682e-4ef3-ba23-9a31dc21482c" />

---

### Step 6 — Test tolerationSeconds (Grace Period Before Eviction)

```bash
kubectl apply -f pod-toleration-seconds.yml
kubectl get pods -o wide  # confirm it's on the worker node

# Add the matching NoExecute taint
kubectl taint nodes <worker-node-name> maintenance=true:NoExecute

# The pod will stay for tolerationSeconds (120s in the example), then get evicted
kubectl get pods -w
```

This models a graceful drain where pods with active work get time to finish before eviction.

---

### Step 7 — Remove the Taint and Clean Up

```bash
# Remove all taints added in this lab
kubectl taint nodes <worker-node-name> gpu=true:NoSchedule-
kubectl taint nodes <worker-node-name> maintenance=true:NoExecute-

# Verify no taints remain (except system ones)
kubectl describe node <worker-node-name> | grep Taints

# Delete all pods created in this lab
kubectl delete pod gpu-workload plain-pod toleration-grace-pod
```
<img width="971" height="40" alt="image" src="https://github.com/user-attachments/assets/05568d3f-ba90-4b4d-9779-6aa8c57c824d" />    
<img width="1031" height="40" alt="image" src="https://github.com/user-attachments/assets/f2c6d6c1-41ca-46e0-9383-fb64f54486f8" />    
<img width="809" height="535" alt="image" src="https://github.com/user-attachments/assets/ddc8627e-abb6-47eb-a164-afe3bebf32be" />    
<img width="879" height="40" alt="image" src="https://github.com/user-attachments/assets/263bc9c1-55a4-44c2-b1eb-4f3a562bb745" />    
<img width="879" height="40" alt="image" src="https://github.com/user-attachments/assets/d6232d2b-e056-4241-939b-c5fd6bffc326" />

---

## Lab Manifests

### `pod-no-toleration.yml` — A plain pod with no tolerations
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: plain-pod
spec:
  containers:
    - name: nginx
      image: nginx:1.25.3
```

### `pod-with-toleration.yml` — Pod that tolerates the gpu taint
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: gpu-workload
spec:
  tolerations:
    - key: "gpu"
      operator: "Equal"
      value: "true"
      effect: "NoSchedule"
  containers:
    - name: gpu-app
      image: nginx:1.25.3
```

### `pod-toleration-seconds.yml` — Pod that tolerates NoExecute but with a 120s grace period
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: toleration-grace-pod
spec:
  tolerations:
    - key: "maintenance"
      operator: "Equal"
      value: "true"
      effect: "NoExecute"
      tolerationSeconds: 120
  containers:
    - name: app
      image: nginx:1.25.3
```

---

## Taints vs Node Affinity — Know the Difference

Both features control which nodes a pod can land on, but they work from opposite directions and serve different purposes.

| Feature | Direction | Mechanism | Use Case |
|---|---|---|---|
| **Taint** | Node → Pod | Node pushes pods away | "This node rejects most pods" |
| **Toleration** | Pod → Node | Pod opts in to a tainted node | "This pod can go to that restricted node" |
| **Node Affinity** | Pod → Node | Pod requests specific nodes by label | "This pod prefers/requires these nodes" |
| **NodeSelector** | Pod → Node | Pod requires exact node labels | Simple version of Node Affinity |

```
Taints + Tolerations alone:
─────────────────────────────────────────────────────
  Tainted node is "open" to toleration holders
  But the scheduler doesn't have to pick that node
  Pod may still land on a non-tainted node

Taints + Tolerations + Node Affinity together:
─────────────────────────────────────────────────────
  Taint blocks all pods without the toleration
  Node Affinity pulls the right pods toward that node
  Result: dedicated node assignment
```

**Example — Dedicated GPU node:**
```yaml
spec:
  tolerations:
    - key: "gpu"
      operator: "Equal"
      value: "true"
      effect: "NoSchedule"
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
          - matchExpressions:
              - key: gpu
                operator: In
                values:
                  - "true"
```

> 💡 The toleration lets the pod past the bouncer. The node affinity tells the scheduler to actively pick that node. You need both for a fully dedicated node.

---

## Real-World Use Cases

### 1. GPU / Specialized Hardware Nodes

Nodes with GPUs are expensive. Tainting them prevents general workloads from landing there and wasting GPU capacity.

```bash
kubectl taint nodes gpu-node-1 hardware=gpu:NoSchedule
```

Only pods with the matching toleration (ML training jobs, inference services) are scheduled there.

---

### 2. Node Maintenance / Cordoning with Eviction

When you need to take a node down for patching or replacement:

```bash
# Stop new pods from scheduling
kubectl taint nodes node1 maintenance=true:NoSchedule

# Evict existing pods gracefully (they reschedule elsewhere)
kubectl taint nodes node1 maintenance=true:NoExecute
```

`kubectl drain` does exactly this under the hood.

---

### 3. Dedicated Nodes for a Team or Workload

Reserve a set of nodes for a specific team (e.g., the data team) so their jobs don't compete with application pods:

```bash
kubectl taint nodes data-node-1 team=data:NoSchedule
kubectl taint nodes data-node-2 team=data:NoSchedule
```

Data team pods carry the toleration; everyone else is blocked.

---

### 4. Control-Plane Isolation (Built-In)

Kubernetes itself uses this pattern. The control-plane node carries:

```
node-role.kubernetes.io/control-plane:NoSchedule
```

This is why `kubectl run` pods don't land on the control plane — they don't have the toleration. DaemonSet pods for kube-proxy and CNI plugins do carry a broad `Exists` toleration so they can run everywhere, including the control plane.

---

### 5. Spot / Preemptible Nodes

Cloud spot instances can be reclaimed at any time. Taint them so only fault-tolerant batch jobs (which explicitly opt in) are scheduled there:

```bash
kubectl taint nodes spot-node-1 lifecycle=spot:NoSchedule
```

---

## Interview Q&A — Straight to the Point

**Q: What is a taint?**
A taint is a key-value-effect tuple applied to a node that repels pods from being scheduled there unless the pod explicitly tolerates it. Example: `gpu=true:NoSchedule`.

---

**Q: What is a toleration?**
A toleration is a field in a pod spec that tells the scheduler the pod accepts a specific taint on a node. It doesn't attract the pod to that node — it just removes the scheduling block.

---

**Q: What are the three taint effects and when do you use each?**
`NoSchedule` blocks new pods but leaves existing ones alone — use it to stop future scheduling on a node. `PreferNoSchedule` is a soft version — the scheduler tries to avoid the node but uses it if nothing else fits. `NoExecute` both blocks new pods and evicts existing ones without a matching toleration — use it for maintenance or draining a node.

---

**Q: Does a toleration guarantee a pod lands on the tainted node?**
No. A toleration only removes the block. The scheduler still picks the node based on resource availability and other rules. Combine a toleration with `nodeAffinity` or `nodeSelector` to actually direct the pod to that specific node.

---

**Q: What happens if you add a NoSchedule taint to a node that already has running pods?**
Nothing happens to the running pods — they stay. `NoSchedule` only affects future scheduling decisions. To also evict existing pods, use `NoExecute`.

---

**Q: What is `tolerationSeconds` used for?**
It applies only to `NoExecute` tolerations. It sets how long a pod stays on a node after the `NoExecute` taint is added before being evicted. If omitted, the pod is never evicted while the toleration holds. This is useful for giving jobs a grace window to finish before eviction.

---

**Q: What's the difference between `operator: Equal` and `operator: Exists`?**
`Equal` matches a taint when the key, value, and effect all match — you must specify the value. `Exists` matches any taint with that key, regardless of the value — useful when you don't control what value is set on the node.

---

**Q: How does Kubernetes handle `NoExecute` taints for DaemonSet pods?**
Kubernetes automatically adds `tolerationSeconds` tolerations for `node.kubernetes.io/not-ready` and `node.kubernetes.io/unreachable` to DaemonSet pods. This keeps DaemonSet pods running during brief node issues while still allowing eviction if the node stays unhealthy.

---

**Q: What is the difference between taints/tolerations and node affinity?**
Taints and tolerations are node-driven repulsion — a node rejects pods that don't opt in. Node affinity is pod-driven attraction — a pod requests specific nodes. For a dedicated node, you need both: taints to block everyone else and affinity to pull the right pods there.

---

**Q: How does `kubectl drain` relate to taints?**
`kubectl drain` cordons the node (adds `NoSchedule`) and then evicts all pods. Internally, eviction under `NoExecute` is what moves the pods. After draining, you un-taint and uncordon the node to bring it back into rotation.

---

## Common Mistakes & Gotchas

| Mistake | Why It's Wrong | Fix |
|---|---|---|
| Adding a toleration and expecting the pod to land on the tainted node | A toleration removes the block; it doesn't direct scheduling | Combine with `nodeAffinity` or `nodeSelector` |
| Using `NoSchedule` and expecting existing pods to be evicted | `NoSchedule` only affects new pods | Use `NoExecute` to also evict running pods |
| Forgetting the `-` suffix when removing a taint | `kubectl taint nodes node1 key=value:Effect` *adds* a taint; `key=value:Effect-` removes it | Always append `-` to remove |
| Toleration `key`/`value`/`effect` doesn't exactly match the node taint | The toleration won't match and the pod is still blocked | Copy the exact taint string from `kubectl describe node` |
| Using `operator: Exists` with a `value` field | Invalid — `Exists` ignores value; specifying one causes a validation error | Remove `value` when using `operator: Exists` |
| Applying `tolerationSeconds` on a `NoSchedule` toleration | `tolerationSeconds` is only valid for `NoExecute` | Remove it or change the effect |
| Draining a node without first adding `NoSchedule` | New pods can be scheduled while you're evicting old ones | Always cordon (taint with `NoSchedule`) before draining |
| Broad `operator: Exists` with no key on a user pod | The pod tolerates every taint, including control-plane taints | Scope tolerations to the specific key and effect you need |

---

## Files in This Lab

```
05-taints-and-tolerations/
├── pod-no-toleration.yml         ← Plain pod with no tolerations (gets blocked)
├── pod-with-toleration.yml       ← Pod with NoSchedule toleration for gpu=true
├── pod-toleration-seconds.yml    ← Pod with NoExecute toleration + 120s grace period
└── README.md                     ← This file
```

---

## ✍️ Author

**[Himanshu Kumar](https://www.linkedin.com/in/h1manshu-kumar/)** - Learning by building, documenting, and sharing 🚀

---
<div align="center">

**Built while learning Kubernetes hands-on.**
*The best way to understand taints is to taint a node, watch pods go Pending, then add the toleration and watch the scheduler unblock.*

</div>
