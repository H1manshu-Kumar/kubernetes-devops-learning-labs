# 📐 Kubernetes Vertical Pod Autoscaler (VPA) — Deep Dive

> **Lab Series:** Advanced Features & Configs → 07 VPA
> **Difficulty:** Intermediate
> **Estimated Time:** 45–60 minutes
> **Focus:** Understand how VPA automatically right-sizes container resource requests based on actual usage — from theory to hands-on to interview-ready

---

## 📌 Table of Contents

1. [Why VPA Exists](#why-vpa-exists)
2. [How VPA Works — The Control Loop](#how-vpa-works--the-control-loop)
3. [VPA Architecture — What's Actually Happening](#vpa-architecture--whats-actually-happening)
4. [VPA Update Modes — The Four Modes Explained](#vpa-update-modes--the-four-modes-explained)
5. [Prerequisites — Installing VPA](#prerequisites--installing-vpa)
6. [Manifest Breakdown — Field by Field](#manifest-breakdown--field-by-field)
7. [Hands-On Lab](#hands-on-lab)
8. [Reading VPA Recommendations](#reading-vpa-recommendations)
9. [VPA in Production — What Changes](#vpa-in-production--what-changes)
10. [VPA vs HPA vs Manual Scaling](#vpa-vs-hpa-vs-manual-scaling)
11. [Interview Q&A — Straight to the Point](#interview-qa--straight-to-the-point)
12. [Common Mistakes & Gotchas](#common-mistakes--gotchas)

---

## Why VPA Exists

When you deploy a container in Kubernetes, you set `resources.requests` and `resources.limits` manually. The problem: you're guessing.

- **Too low:** The container gets throttled or OOMKilled, your app slows down or crashes.
- **Too high:** You waste cluster capacity — every other workload gets fewer resources, and you pay for headroom that's never used.

There's no good way to know the right values upfront without profiling your app under real load. VPA solves this by watching your containers over time and telling you (or automatically applying) the resource requests they actually need.

| Scenario | Static Requests | VPA |
|---|---|---|
| App is under-resourced and getting OOMKilled | ❌ You notice only after the crash | ✅ VPA raises memory requests proactively |
| App has 10× the CPU it ever uses | ❌ You're wasting cluster capacity silently | ✅ VPA recommends (or sets) a lower request |
| Newly deployed app — no usage data yet | ❌ You're guessing values from docs | ✅ VPA builds a profile and updates within hours |
| App's resource needs change over time | ❌ Manual re-tuning required | ✅ VPA continuously adapts to observed usage |

> 💡 **The Rule:** Use VPA to right-size `requests` on workloads where you don't know (or can't accurately estimate) actual resource consumption. It doesn't increase pod count — it adjusts the size of each individual pod.

---

## How VPA Works — The Control Loop

VPA runs three separate components in the cluster, each with a distinct role. Together they form a feedback loop:

```
Continuously (every few seconds):

  1. VPA Recommender watches historical and live resource usage
     from the Metrics Server / Prometheus
           │
           ▼
  2. Recommender calculates target requests for each container
     based on observed CPU and memory consumption
           │
           ▼
  3. Recommendation is stored in the VPA object's status field
           │
           ▼
  4. If updateMode = "Auto" or "Recreate":
     VPA Updater checks if running pods are outside the recommended range
           │
           ▼
  5. Updater evicts pods that need resizing
           │
           ▼
  6. VPA Admission Controller intercepts the new pod creation
     and rewrites resource requests/limits before the pod starts
```

### The Key Difference from HPA

HPA changes **how many** pods run. VPA changes **how big** each pod is. VPA does not add or remove pods — it resizes them, which in `Auto` mode means evicting the existing pod and letting the Admission Controller inject updated values when the replacement starts.

> ⚠️ This means VPA **restarts your pods** when it applies changes in `Auto` or `Recreate` mode. This is expected behavior, not a failure.

---

## VPA Architecture — What's Actually Happening

```
┌──────────────────────────────────────────────────────────────────────┐
│                          Kubernetes Cluster                          │
│                                                                      │
│  ┌─────────────┐   resource     ┌──────────────────────┐             │
│  │   Kubelet   │ ─────────────► │   Metrics Server     │             │
│  │  (each node)│   metrics      │                      │             │
│  └─────────────┘                └──────────┬───────────┘             │
│                                            │  feeds usage data       │
│                                            ▼                         │
│                                 ┌──────────────────────┐             │
│                                 │   VPA Recommender    │             │
│                                 │  (builds usage model,│             │
│                                 │   writes to VPA      │             │
│                                 │   status.recommendation)          │
│                                 └──────────┬───────────┘             │
│                                            │                         │
│                        ┌───────────────────┼──────────────────┐      │
│                        ▼                                      ▼      │
│            ┌──────────────────────┐             ┌────────────────────┐│
│            │    VPA Updater       │             │  VPA Admission     ││
│            │  (evicts pods that   │             │  Controller        ││
│            │   are out of range)  │             │  (rewrites requests││
│            └──────────┬───────────┘             │   on new pods)     ││
│                       │  evicts                 └────────┬───────────┘│
│                       ▼                                  │ injects    │
│            ┌──────────────────────┐                      │ updated    │
│            │     Deployment       │                      │ resources  │
│            │  apache-deployment   │◄─────────────────────┘            │
│            └──────────┬───────────┘                                   │
│                       │  owns                                         │
│            ┌──────────┴──────────┐                                    │
│            ▼                     ▼                                    │
│         ┌──────┐             ┌──────┐                                 │
│         │ Pod  │             │ Pod  │  ← requests rewritten at start  │
│         └──────┘             └──────┘                                 │
└──────────────────────────────────────────────────────────────────────┘
```

**Key components:**

| Component | Role |
|---|---|
| **Metrics Server** | Provides live CPU and memory usage per container to the Recommender |
| **VPA Recommender** | Analyses historical usage, computes `lowerBound`, `target`, and `upperBound` recommendations, and writes them to the VPA object's `status` |
| **VPA Updater** | In `Auto`/`Recreate` mode, identifies pods whose current requests fall outside the recommended range and evicts them so they can be recreated with updated values |
| **VPA Admission Controller** | A mutating webhook that intercepts pod creation requests and rewrites `resources.requests` (and optionally `limits`) with VPA's recommended values before the pod is scheduled |

---

## VPA Update Modes — The Four Modes Explained

The `updateMode` field in `spec.updatePolicy` is the most important decision you make with VPA. It controls whether VPA just watches, recommends, or actively changes your pods.

| Mode | What VPA Does | Pod Restarted? | Use Case |
|---|---|---|---|
| `"Off"` | Computes recommendations and stores them in `status`. Does nothing else. | ❌ Never | Observe what VPA would recommend without any changes — safe for production analysis |
| `"Initial"` | Applies recommendations only when a pod is **first created** (via the Admission Controller). Never evicts running pods. | Only on creation | Useful for new deployments; running pods are never touched |
| `"Recreate"` | Applies recommendations at creation AND evicts running pods when their requests are out of range. | ✅ When out of range | Aggressive; use when fresh recommendations always matter more than uptime |
| `"Auto"` | Currently identical to `Recreate`. In future Kubernetes versions, may apply in-place updates without pod restart (tracked in KEP-1287). | ✅ When out of range | Standard production mode when downtime from restarts is acceptable |

> 💡 **For learning and observation:** Start with `"Off"`. You can read the recommendations, verify they make sense, and then switch to `"Auto"` once you trust VPA's judgement on your workload.

---

## Prerequisites — Installing VPA

Unlike HPA, VPA is **not built into Kubernetes**. It is a separate add-on that must be installed. The VPA project is maintained at `kubernetes/autoscaler`.

### Check if VPA is already installed

```bash
kubectl get crd | grep verticalpodautoscaler
```

If you see `verticalpodautoscalers.autoscaling.k8s.io`, VPA is installed.

### Install VPA from source

```bash
# Clone the autoscaler repo
git clone https://github.com/kubernetes/autoscaler.git
cd autoscaler/vertical-pod-autoscaler

# Install VPA components (Recommender, Updater, Admission Controller)
./hack/vpa-up.sh
```

### Verify the installation

```bash
# All three VPA components should be Running
kubectl get pods -n kube-system | grep vpa

# The VPA CRD should exist
kubectl get crd verticalpodautoscalers.autoscaling.k8s.io
```

Expected output:
```
vpa-admission-controller-xxxxxxx   1/1   Running
vpa-recommender-xxxxxxx            1/1   Running
vpa-updater-xxxxxxx                1/1   Running
```

### Install on Minikube

```bash
# Minikube does not have a built-in addon for VPA.
# Use the same method above after starting your cluster.
minikube start
git clone https://github.com/kubernetes/autoscaler.git
cd autoscaler/vertical-pod-autoscaler && ./hack/vpa-up.sh
```

> ⚠️ The `vpa-up.sh` script also installs the Metrics Server if it isn't already present. VPA's Recommender depends on the Metrics Server for live usage data.

---

## Manifest Breakdown — Field by Field

This lab uses four manifests. Here's what each one does and why every field matters.

### `namespace.yml`

```yaml
kind: Namespace
apiVersion: v1
metadata:
  name: apache       # Isolates all VPA lab resources in their own namespace
```

---

### `deployment.yml`

```yaml
kind: Deployment
apiVersion: apps/v1
metadata:
  name: apache-deployment
  namespace: apache
spec:
  replicas: 1
  selector:
    matchLabels:
      app: apache
  template:
    metadata:
      name: apache
      labels:
        app: apache
    spec:
      containers:
      - name: apache
        image: httpd:latest
        ports:
        - containerPort: 80
        resources:
          requests:
            cpu: 100m          # Starting point — VPA will adjust this
            memory: 128Mi      # Starting point — VPA will adjust this
          limits:
            cpu: 200m
            memory: 256Mi
```

> 💡 Unlike HPA, VPA does **not require** `resources.requests` to be set — it will work even without them. However, setting initial values gives VPA a baseline to compare against, and it makes the Recommender's first output more meaningful.

---

### `service.yml`

```yaml
kind: Service
apiVersion: v1
metadata:
  name: apache-service
  namespace: apache
spec:
  selector:
    app: apache
  ports:
    - protocol: TCP
      port: 80         # Port exposed inside the cluster
      targetPort: 80   # Port the container listens on
  type: ClusterIP
```

The Service is used here to give the load-testing pod a stable DNS name: `apache-service.apache.svc.cluster.local`. VPA itself does not interact with the Service.

---

### `vpa.yml`

```yaml
apiVersion: autoscaling.k8s.io/v1      # VPA's own API group — not the core autoscaling group
kind: VerticalPodAutoscaler
metadata:
  name: apache-vpa
  namespace: apache

spec:
  targetRef:                           # What to watch and resize
    apiVersion: apps/v1
    kind: Deployment
    name: apache-deployment            # Must match the Deployment name exactly

  updatePolicy:
    updateMode: "Auto"                 # Evict and recreate pods with updated requests
```

### Every VPA Field Explained

| Field | Required | Purpose |
|---|---|---|
| `apiVersion: autoscaling.k8s.io/v1` | ✅ | VPA lives in its own API group, not `autoscaling/v2` like HPA |
| `targetRef` | ✅ | The Deployment (or StatefulSet, DaemonSet) this VPA watches and resizes |
| `targetRef.name` | ✅ | Must exactly match the target Deployment's `metadata.name` |
| `updatePolicy.updateMode` | ❌ | Defaults to `"Auto"`. Controls whether VPA only recommends or also applies changes |
| `resourcePolicy` | ❌ | Optional. Lets you pin min/max bounds per container or exclude containers from VPA control |

### Optional: `resourcePolicy` for per-container control

```yaml
spec:
  resourcePolicy:
    containerPolicies:
    - containerName: apache
      minAllowed:
        cpu: 50m          # VPA will never recommend below this
        memory: 64Mi
      maxAllowed:
        cpu: 1            # VPA will never recommend above this
        memory: 512Mi
      controlledResources: ["cpu", "memory"]   # Which resources VPA manages
```

> 💡 `resourcePolicy` is the right place to guard against VPA recommending values that would exceed your node size or violate your cost constraints.

---

## Hands-On Lab

### Prerequisites
- A running Kubernetes cluster (Minikube, Kind, EKS, GKE, or AKS)
- `kubectl` configured and working (`kubectl cluster-info` to verify)
- VPA installed and all three components running (`kubectl get pods -n kube-system | grep vpa`)
- Metrics Server running (`kubectl top nodes` returns data)

---

### Step 1 — Deploy Everything

```bash
kubectl apply -f apache/namespace.yml
kubectl apply -f apache/deployment.yml
kubectl apply -f apache/service.yml
kubectl apply -f apache/vpa.yml
```

Verify everything is up:

```bash
kubectl get all -n apache
kubectl get vpa -n apache
```

Expected VPA output:

```
NAME         MODE   CPU   MEM    PROVIDED   AGE
apache-vpa   Auto                False      15s
```

`PROVIDED: False` means VPA hasn't collected enough data yet to make a recommendation. This is normal — it takes a few minutes.

---

### Step 2 — Verify the Initial State

```bash
# Check the deployment
kubectl get deployment apache-deployment -n apache

# Check the VPA object
kubectl get vpa apache-vpa -n apache

# Check the pod and its current resource configuration
kubectl get pods -n apache
kubectl describe pod <pod-name> -n apache | grep -A 6 "Requests:"
```

The pod's requests should currently match what you set in `deployment.yml`:
```
Requests:
  cpu:     100m
  memory:  128Mi
```

After VPA collects data and applies a recommendation, this will change.

---

### Step 3 — Generate Load So VPA Has Data to Work With

Run a load generator to give VPA real usage data:

```bash
kubectl run load-generator \
  --image=busybox:1.28 \
  --restart=Never \
  -n apache \
  -- /bin/sh -c "while true; do wget -q -O- http://apache-service.apache.svc.cluster.local; done"
```

Let it run for at least **5–10 minutes**. VPA's Recommender needs a window of observations before it generates a recommendation. While it runs, watch the pod's resource consumption:

```bash
kubectl top pods -n apache
```

---

### Step 4 — Read the VPA Recommendation

After a few minutes, check the VPA object's status:

```bash
kubectl describe vpa apache-vpa -n apache
```

Look for the `Status` section. You'll see output like:

```
Status:
  Conditions:
    Last Transition Time:  2024-01-15T10:30:00Z
    Status:                True
    Type:                  RecommendationProvided
  Recommendation:
    Container Recommendations:
      Container Name:  apache
      Lower Bound:
        Cpu:     25m
        Memory:  262144k
      Target:
        Cpu:     60m
        Memory:  300Mi
      Uncapped Target:
        Cpu:     60m
        Memory:  300Mi
      Upper Bound:
        Cpu:     300m
        Memory:  512Mi
```

Also check with the short view:

```bash
kubectl get vpa apache-vpa -n apache
```

```
NAME         MODE   CPU   MEM    PROVIDED   AGE
apache-vpa   Auto   60m   300Mi  True       8m
```

`PROVIDED: True` means VPA now has a recommendation and (in `Auto` mode) will apply it.

---

### Step 5 — Watch VPA Apply the Recommendation

In `Auto` mode, VPA will evict the running pod and let the Admission Controller inject the new resource values when the replacement pod starts.

Watch for the eviction and recreation:

```bash
kubectl get pods -n apache -w
```

You'll see the existing pod terminate and a new one start. Once the new pod is running, inspect its resources:

```bash
kubectl describe pod <new-pod-name> -n apache | grep -A 6 "Requests:"
```

The requests will now reflect VPA's recommendation, not the values you wrote in `deployment.yml`:

```
Requests:
  cpu:     60m       ← set by VPA Admission Controller, not your manifest
  memory:  300Mi     ← set by VPA Admission Controller, not your manifest
```

> 💡 Your `deployment.yml` is **not modified on disk**. VPA injects the new values at pod-creation time via the mutating Admission Controller webhook. If you delete and re-apply the VPA object, it will re-apply its recommendation on the next pod start.

---

### Step 6 — Inspect the Full VPA Status

```bash
kubectl describe vpa apache-vpa -n apache
```

**Understanding the four recommendation values:**

| Field | Meaning |
|---|---|
| `lowerBound` | The minimum VPA recommends. Setting requests below this risks OOMKills or CPU throttling |
| `target` | The value VPA actually applies in `Auto`/`Recreate` mode — the "just right" estimate |
| `upperBound` | The maximum VPA recommends before it considers the pod over-resourced |
| `uncappedTarget` | What VPA would recommend if no `resourcePolicy` min/max bounds were set |

---

### Step 7 — Stop the Load

```bash
kubectl delete pod load-generator -n apache
```

If you leave VPA running and the load drops, the Recommender will gradually revise its recommendation downward. In `Auto` mode, it will eventually evict the pod again and restart it with lower requests. This can take significantly longer than the initial scale-up — VPA is conservative about lowering requests to avoid instability.

---

### Step 8 — Switch to `Off` Mode for Safe Observation

If you want to keep VPA recommending without touching your pods, patch the update mode:

```bash
kubectl patch vpa apache-vpa -n apache \
  --type='merge' \
  -p='{"spec":{"updatePolicy":{"updateMode":"Off"}}}'
```

Now VPA will keep updating `status.recommendation` but will never evict or restart a pod. Use this in production when you want to observe what VPA would do before committing to automatic updates.

---

### Step 9 — Clean Up

```bash
kubectl delete namespace apache
```

This removes the namespace and everything inside it: Deployment, Pods, Service, and VPA object.

---

## Reading VPA Recommendations

The `status.recommendation` section of a VPA object is where all the useful information lives. Here's how to interpret it in full:

```bash
kubectl get vpa apache-vpa -n apache -o yaml
```

```yaml
status:
  conditions:
  - lastTransitionTime: "2024-01-15T10:30:00Z"
    status: "True"
    type: RecommendationProvided      # False until enough data is collected
  recommendation:
    containerRecommendations:
    - containerName: apache
      lowerBound:
        cpu: 25m                      # Safe minimum — don't go below this
        memory: 262144k
      target:
        cpu: 60m                      # VPA will apply this in Auto/Recreate mode
        memory: 300Mi
      uncappedTarget:
        cpu: 60m                      # Same as target when no resourcePolicy bounds are set
        memory: 300Mi
      upperBound:
        cpu: 300m                     # Anything above this is considered wasteful
        memory: 512Mi
```

**What to do with this information:**

- If your current `requests` are below `lowerBound`, your pod is under-resourced — raise the requests.
- If your current `requests` are above `upperBound`, you're wasting resources — lower the requests.
- The `target` value is what you should use if you want to manually apply VPA's recommendation without enabling `Auto` mode.

---

## VPA in Production — What Changes

The manifests in this lab are intentionally minimal. In production:

```yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: apache-vpa
  namespace: apache
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: apache-deployment

  updatePolicy:
    updateMode: "Off"              # Start with Off in production — observe before you automate

  resourcePolicy:
    containerPolicies:
    - containerName: apache
      minAllowed:
        cpu: 50m                   # Never recommend below your baseline
        memory: 64Mi
      maxAllowed:
        cpu: 2                     # Never recommend above your node's allocatable capacity
        memory: 2Gi
      controlledResources:
      - cpu
      - memory
```

**Other production considerations:**

- Start with `updateMode: "Off"` for the first 24–48 hours. Read the recommendations, compare them to your actual `requests`, and validate before switching to `Auto`.
- VPA restarts pods to apply changes. For single-replica Deployments, this means brief downtime. Set `minReplicas: 2` on the Deployment, or use a `PodDisruptionBudget`, to ensure at least one pod stays up during eviction.
- Do not use VPA `Auto`/`Recreate` with `minReplicas: 1` on critical services. The eviction will take the service temporarily to zero pods.
- Set `maxAllowed` in `resourcePolicy` to something below your largest node's allocatable CPU/memory. If VPA recommends more than a node can provide, the pod will be unschedulable after eviction.
- Pin image tags. `httpd:latest` changes unpredictably. Use `httpd:2.4.59`.

---

## VPA vs HPA vs Manual Scaling

| | Manual Scaling | HPA | VPA |
|---|---|---|---|
| **What it scales** | Pod count | Pod count | Pod CPU/memory requests |
| **Trigger** | You (`kubectl scale`) | Metric threshold (CPU, memory, custom) | Historical and live resource usage |
| **Reaction time** | Immediate (you decide) | ~15–30 seconds | Minutes to hours (needs observation window) |
| **Causes pod restarts?** | No (just changes replica count) | No | ✅ Yes — in `Auto`/`Recreate` mode |
| **Needs Metrics Server?** | No | ✅ Yes | ✅ Yes (Recommender depends on it) |
| **Built into Kubernetes?** | ✅ Yes | ✅ Yes | ❌ No — separate add-on |
| **Best for** | Planned, predictable changes | Variable traffic, stateless apps | Right-sizing requests, batch jobs, apps with unpredictable memory needs |
| **Risk** | Human error, delayed reaction | Needs Metrics Server; thrashing if misconfigured | Pod restarts when applying recommendations |

### When to use which

- **HPA:** Your app gets more traffic → you need more pods. Use HPA.
- **VPA:** Your app is using more memory than you requested, or less CPU than you allocated. Use VPA to right-size the requests.
- **Both together:** Valid, but with restrictions — see the warning below.

> ⚠️ **HPA + VPA conflict:** Do not run HPA (CPU/memory based) and VPA on the same Deployment simultaneously. VPA changes `requests`, which shifts the baseline HPA uses to compute utilization percentages, creating an unstable feedback loop. If you need both, either:
> 1. Use HPA on custom metrics (not CPU/memory), or
> 2. Use VPA in `Off` mode (recommendations only) while HPA handles scaling, or
> 3. Use a Kubernetes-native autoscaling tool like **KEDA** that separates these concerns cleanly.

---

## Interview Q&A — Straight to the Point

**Q: What is VPA in Kubernetes?**
VPA (VerticalPodAutoscaler) is a Kubernetes add-on that automatically adjusts container resource `requests` (and optionally `limits`) based on observed historical and live usage. Instead of adding more pods like HPA, it resizes individual pods to better match their actual resource consumption.

---

**Q: What are the three components of VPA and what does each do?**
- **Recommender:** Watches CPU and memory usage via the Metrics Server, builds a statistical model of each container's consumption, and writes `lowerBound`, `target`, and `upperBound` recommendations to the VPA object's `status`.
- **Updater:** Checks whether running pods' current requests fall outside the recommended range. If they do (and `updateMode` is `Auto` or `Recreate`), it evicts those pods so they restart with updated values.
- **Admission Controller:** A mutating webhook that intercepts new pod creation requests and rewrites `resources.requests` with VPA's recommended values before the pod is scheduled.

---

**Q: What are the VPA update modes and when would you use each?**
- `Off` — Recommend only, never touch pods. Use for safe observation in production.
- `Initial` — Apply recommendations only at pod creation. Never evict running pods. Use for new deployments where you want VPA's input without disrupting running workloads.
- `Recreate` — Apply at creation and evict running pods when out of range.
- `Auto` — Currently identical to `Recreate`. May eventually support in-place updates without restarts.

---

**Q: Does VPA modify your manifest files on disk?**
No. VPA applies recommendations through the Admission Controller webhook at pod-creation time. Your `deployment.yml` on disk is unchanged. The actual `resources.requests` on the running pod differ from what's in the manifest.

---

**Q: What is the difference between `target`, `lowerBound`, and `upperBound` in a VPA recommendation?**
- `target` — the value VPA applies in `Auto`/`Recreate` mode. The statistically-derived "just right" estimate.
- `lowerBound` — the minimum VPA considers safe. Below this, the container risks OOMKills or CPU throttling.
- `upperBound` — the maximum before VPA considers the pod over-resourced and wasteful.

---

**Q: Why does VPA restart pods to apply recommendations?**
Kubernetes does not support changing `resources.requests` on a running container in-place (as of stable Kubernetes). To apply new request values, the pod must be deleted and recreated. VPA's Updater triggers this eviction, and the Admission Controller injects the new values when the replacement pod starts. In-place resource updates are being tracked in KEP-1287 but are not yet stable.

---

**Q: Can you use VPA and HPA together on the same Deployment?**
Not safely if both use CPU or memory. VPA changes `requests`, which is what HPA uses as the baseline for its utilization percentage. This creates a feedback loop: VPA increases requests → HPA sees lower utilization → HPA scales down → VPA sees different usage patterns. Use HPA on custom metrics if you need both, or use VPA in `Off` mode while HPA handles scaling.

---

**Q: Is VPA built into Kubernetes?**
No. VPA is a separate add-on maintained in the `kubernetes/autoscaler` GitHub repository. It must be installed manually, unlike HPA which is part of the core controller manager.

---

**Q: What happens if VPA recommends more CPU/memory than any node in the cluster can provide?**
The Updater evicts the pod and the Admission Controller injects the new (too-large) requests. The pod then fails to schedule because no node has enough allocatable resources. It stays in `Pending`. This is why `maxAllowed` in `resourcePolicy` is important — it caps VPA's recommendations to values your nodes can actually satisfy.

---

**Q: Does VPA need `resources.requests` to be pre-set on the container?**
No — unlike HPA, VPA works even if no initial requests are set. It will observe the container's actual usage and generate a recommendation from scratch. Setting initial requests is good practice but not a hard requirement for VPA to function.

---

**Q: What is `uncappedTarget` in VPA recommendations?**
It is what VPA would recommend if no `resourcePolicy.containerPolicies.minAllowed` or `maxAllowed` bounds were set. When no `resourcePolicy` is configured, `uncappedTarget` and `target` are identical. When bounds are configured and VPA's raw recommendation hits a cap, `uncappedTarget` shows the raw value and `target` shows the capped value.

---

## Common Mistakes & Gotchas

| Mistake | Why It's Wrong | Fix |
|---|---|---|
| VPA not installed, only HPA assumed | VPA is not built into Kubernetes. `kubectl apply -f vpa.yml` fails with unknown resource | Install VPA via `vpa-up.sh` from the `kubernetes/autoscaler` repo |
| Using `updateMode: "Auto"` on a single-replica Deployment without a PDB | Eviction takes the service to zero pods temporarily | Set `minReplicas: 2` or add a `PodDisruptionBudget` |
| `maxAllowed` not set in `resourcePolicy` | VPA may recommend requests larger than your nodes' allocatable capacity, leaving pods unschedulable after eviction | Always set `maxAllowed` to something below your largest node's capacity |
| Expecting immediate recommendations | VPA needs an observation window (minutes to hours) before `PROVIDED` becomes `True` | Wait and use `kubectl describe vpa` to check the `RecommendationProvided` condition |
| Running HPA (CPU/memory) + VPA (`Auto`) together | VPA changes requests → HPA's utilization baseline shifts → feedback loop | Use HPA on custom metrics, or keep VPA in `Off` mode |
| Assuming your manifest reflects what's running | VPA injects values via Admission Controller at pod start. The manifest and the running pod diverge | Always check `kubectl describe pod` for actual requests, not the manifest file |
| Not setting `resourcePolicy` bounds | VPA may swing recommendations to extremes during unusual load spikes | Use `minAllowed`/`maxAllowed` to constrain recommendations to a sane range |
| Deploying VPA in `Auto` mode directly in production | First run gives you no insight into what VPA would change before it changes it | Start with `Off`, validate recommendations for 24–48h, then switch to `Auto` |
| Forgetting the Metrics Server dependency | VPA Recommender silently produces no recommendations without usage data | Confirm `kubectl top pods` works; if not, install/fix the Metrics Server first |
| Using VPA on a DaemonSet in `Auto` mode | Evicting DaemonSet pods triggers immediate restart on the same node — it works but causes rolling disruption across every node simultaneously | Use `Initial` mode for DaemonSets so only new pods get updated requests |

---

## Files in This Lab

```
07-vpa/
├── apache/
│   ├── namespace.yml    ← Namespace for isolation
│   ├── deployment.yml   ← Apache httpd Deployment with initial CPU/memory requests
│   ├── service.yml      ← ClusterIP Service for internal access during load testing
│   └── vpa.yml          ← VPA targeting apache-deployment, updateMode Auto
└── README.md            ← This file
```

---

## ✍️ Author

**[Himanshu Kumar](https://www.linkedin.com/in/h1manshu-kumar/)** - Learning by building, documenting, and sharing 🚀

---
<div align="center">

**Built while learning Kubernetes hands-on.**
*The best way to understand VPA is to deploy an app, generate real load, and watch the recommendations appear — then see the pod restart with new requests injected by the Admission Controller.*

</div>
