# ⚖️ Kubernetes Horizontal Pod Autoscaler (HPA) — Deep Dive

> **Lab Series:** Advanced Features & Configs → 06 HPA
> **Difficulty:** Intermediate
> **Estimated Time:** 45–60 minutes
> **Focus:** Understand how HPA automatically scales your workloads based on real metrics — from theory to hands-on to interview-ready

---

## 📌 Table of Contents

1. [Why HPA Exists](#why-hpa-exists)
2. [How HPA Works — The Control Loop](#how-hpa-works--the-control-loop)
3. [HPA Architecture — What's Actually Happening](#hpa-architecture--whats-actually-happening)
4. [Prerequisites — Metrics Server](#prerequisites--metrics-server)
5. [Manifest Breakdown — Field by Field](#manifest-breakdown--field-by-field)
6. [Hands-On Lab](#hands-on-lab)
7. [Scaling Behavior — Scale-Up vs Scale-Down](#scaling-behavior--scale-up-vs-scale-down)
8. [HPA in Production — What Changes](#hpa-in-production--what-changes)
9. [HPA vs Manual Scaling vs VPA](#hpa-vs-manual-scaling-vs-vpa)
10. [Interview Q&A — Straight to the Point](#interview-qa--straight-to-the-point)
11. [Common Mistakes & Gotchas](#common-mistakes--gotchas)

---

## Why HPA Exists

Manual scaling (`kubectl scale deployment ...`) works fine in a lab. In production, traffic is never constant — it spikes, drops, and behaves unpredictably. Statically sizing your replicas means you either:

- **Over-provision** — pay for idle capacity 24/7, or
- **Under-provision** — your app gets crushed during traffic spikes

HPA solves this by watching a metric (CPU, memory, or custom) and automatically adjusting the replica count to match actual demand.

| Scenario | Manual Scaling | HPA |
|---|---|---|
| Traffic spike at 2am | ❌ You have to wake up and scale | ✅ HPA scales up automatically |
| Traffic drops after a sale | ❌ You're paying for idle pods | ✅ HPA scales down automatically |
| Gradual traffic growth over days | ❌ Requires constant monitoring | ✅ HPA tracks and adjusts continuously |
| Response SLA at risk under load | ❌ Reactive — you notice after the fact | ✅ Proactive — scales before pods saturate |

> 💡 **The Rule:** Use HPA for any workload with variable traffic. It is not a replacement for right-sizing your resource requests — it's a complement to it. HPA scales pod count; you still need accurate `requests` for it to work correctly.

---

## How HPA Works — The Control Loop

HPA runs as a control loop in the Kubernetes control plane, checking metrics at a regular interval (default: 15 seconds).

```
Every 15 seconds:

  1. Query Metrics Server for current CPU usage of all pods
           │
           ▼
  2. Calculate desired replica count:
     desiredReplicas = ceil(currentReplicas × (currentUtilization / targetUtilization))
           │
           ▼
  3. If desiredReplicas ≠ currentReplicas → update Deployment's spec.replicas
           │
           ▼
  4. Deployment Controller reconciles → adds or removes pods
```

### The Scaling Formula

```
desiredReplicas = ceil( currentReplicas × ( currentMetricValue / desiredMetricValue ) )
```

**Example — Scale Up:**
- Current replicas: `1`
- CPU target: `50%`
- Actual average CPU across pods: `90%`
- Calculation: `ceil(1 × (90 / 50))` = `ceil(1.8)` = `2` replicas

**Example — Scale Down:**
- Current replicas: `4`
- CPU target: `50%`
- Actual average CPU: `20%`
- Calculation: `ceil(4 × (20 / 50))` = `ceil(1.6)` = `2` replicas

> ⚠️ HPA uses the **average** utilization across all pods, not the highest or lowest single pod. One hot pod and three idle ones may not trigger a scale-up if the average is still below the threshold.

---

## HPA Architecture — What's Actually Happening

```
┌─────────────────────────────────────────────────────────────────┐
│                         Kubernetes Cluster                      │
│                                                                 │
│  ┌─────────────┐    scrapes     ┌──────────────────────┐        │
│  │   Kubelet   │ ─────────────► │   Metrics Server     │        │
│  │  (each node)│  resource      │  (in-memory metrics  │        │
│  └─────────────┘  metrics       │   aggregator)        │        │
│                                 └──────────┬───────────┘        │
│                                            │  exposes           │
│                                            │  metrics API       │
│                                            ▼                    │
│                                 ┌──────────────────────┐        │
│                                 │   HPA Controller     │        │
│                                 │  (polls every 15s)   │        │
│                                 └──────────┬───────────┘        │
│                                            │  updates           │
│                                            │  spec.replicas     │
│                                            ▼                    │
│                                 ┌──────────────────────┐        │
│                                 │     Deployment       │        │
│                                 │  apache-deployment   │        │
│                                 └──────────┬───────────┘        │
│                                            │  owns              │
│                               ┌────────────┼────────────┐       │
│                               ▼            ▼            ▼       │
│                            ┌──────┐    ┌──────┐    ┌──────┐     │
│                            │ Pod  │    │ Pod  │    │ Pod  │     │
│                            └──────┘    └──────┘    └──────┘     │
└─────────────────────────────────────────────────────────────────┘
```

**Key components:**

| Component | Role |
|---|---|
| **Kubelet** | Collects CPU and memory usage from every container on its node |
| **Metrics Server** | Aggregates Kubelet data and exposes it via the `metrics.k8s.io` API |
| **HPA Controller** | Reads the metrics API, runs the scaling formula, and patches the Deployment |
| **Deployment Controller** | Sees the updated `spec.replicas` and adds or removes pods |

---

## Prerequisites — Metrics Server

HPA requires the **Metrics Server** to be running in your cluster. Without it, HPA can't collect CPU/memory data and will report `unknown` for current metrics.

### Check if Metrics Server is installed

```bash
kubectl get deployment metrics-server -n kube-system
```

### Install on Minikube

```bash
minikube addons enable metrics-server
```

### Install on a standard cluster (Kind, EKS, GKE, etc.)

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

> ⚠️ On Kind or self-managed clusters, the Metrics Server may fail TLS verification. If pods stay in `CrashLoopBackOff`, add `--kubelet-insecure-tls` to its deployment args:
> ```bash
> kubectl patch deployment metrics-server -n kube-system \
>   --type='json' \
>   -p='[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'
> ```

### Verify it's working

```bash
# Should show CPU and memory for each node
kubectl top nodes

# Should show CPU and memory for each pod
kubectl top pods -n apache
```

---

## Manifest Breakdown — Field by Field

This lab uses four manifests. Here's what each one does and why every field matters.

### `namespace.yml`

```yaml
kind: Namespace
apiVersion: v1
metadata:
  name: apache       # Isolates all HPA lab resources in their own namespace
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
  replicas: 1                  # HPA will manage this field — start with 1
  selector:
    matchLabels:
      app: apache
  template:
    metadata:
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
            cpu: 100m          # ← REQUIRED for HPA to work
            memory: 128Mi
          limits:
            cpu: 200m
            memory: 256Mi
```

> ⚠️ **Critical:** The `resources.requests.cpu` field is **not optional** when using HPA. The scaling formula is calculated as a percentage of the CPU request. If `requests.cpu` is missing, the HPA controller cannot compute utilization and will report `unknown` — it will never scale.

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
  type: ClusterIP      # Internal only — used by the load generator to reach the pods
```

The Service is needed here not for external traffic, but to give the load-testing pod a stable DNS name to hit: `apache-service.apache.svc.cluster.local`.

---

### `hpa.yml`

```yaml
apiVersion: autoscaling/v2       # v2 supports multiple metric types
kind: HorizontalPodAutoscaler
metadata:
  name: apache-hpa
  namespace: apache

spec:
  scaleTargetRef:                # What to scale
    kind: Deployment
    name: apache-deployment      # Must match the Deployment name exactly
    apiVersion: apps/v1

  minReplicas: 1                 # Never scale below this
  maxReplicas: 5                 # Never scale above this

  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 50   # Scale when average CPU across pods exceeds 50% of their requests
```

### Every HPA Field Explained

| Field | Required | Purpose |
|---|---|---|
| `apiVersion: autoscaling/v2` | ✅ | Use `v2` — `v1` only supports CPU and is deprecated |
| `scaleTargetRef` | ✅ | The Deployment (or StatefulSet, ReplicaSet) this HPA controls |
| `scaleTargetRef.name` | ✅ | Must exactly match the target Deployment's `metadata.name` |
| `minReplicas` | ❌ | Defaults to `1`. HPA will never scale below this, even if load is zero |
| `maxReplicas` | ✅ | Hard ceiling — HPA will never exceed this, even under extreme load |
| `metrics[].type: Resource` | ✅ | Use `Resource` for CPU/memory. `External` and `Object` types exist for custom metrics |
| `resource.name: cpu` | ✅ | The metric to watch (`cpu` or `memory`) |
| `target.type: Utilization` | ✅ | Express target as % of the pod's `requests.cpu`. Alternatively `AverageValue` for absolute values |
| `averageUtilization: 50` | ✅ | The threshold: scale up when average CPU across all pods exceeds 50% of their CPU request |

---

## Hands-On Lab

### Prerequisites
- A running Kubernetes cluster (Minikube, Kind, EKS, GKE, or AKS)
- `kubectl` configured and working (`kubectl cluster-info` to verify)
- Metrics Server installed and healthy (`kubectl top nodes` returns data)

<img width="1041" height="100" alt="image" src="https://github.com/user-attachments/assets/42768b5e-0bf6-4de8-a60e-2a7c5956d737" />    

<img width="753" height="119" alt="image" src="https://github.com/user-attachments/assets/f3f0c2ed-d53a-4cf3-b3fb-4009f2f24624" />

---

### Step 1 — Deploy Everything

```bash
# Apply all manifests at once
kubectl apply -f apache/namespace.yml
kubectl apply -f apache/deployment.yml
kubectl apply -f apache/service.yml
kubectl apply -f apache/hpa.yml
```
<img width="553" height="41" alt="image" src="https://github.com/user-attachments/assets/c5ab5abe-5b7b-4745-b197-8b02dbfa4233" />    

<img width="554" height="42" alt="image" src="https://github.com/user-attachments/assets/7291463e-5710-4cb4-bafd-9458334314af" />    

<img width="534" height="40" alt="image" src="https://github.com/user-attachments/assets/cbc0d971-66ae-447d-a7ea-32084509c4c9" />

<img width="551" height="42" alt="image" src="https://github.com/user-attachments/assets/6eb919ac-6930-4326-b7d5-34bf420aca27" />

---

### Step 2 — Verify the Initial State

```bash
# Check the deployment — should show 1/1
kubectl get deployment apache-deployment -n apache

# Check the HPA — wait until TARGETS shows actual CPU%, not <unknown>
kubectl get hpa apache-hpa -n apache

# Check the pod and its resource usage
kubectl get pods -n apache
kubectl top pods -n apache
```
<img width="753" height="59" alt="image" src="https://github.com/user-attachments/assets/1562fcfe-661f-4fc9-b4d6-5a41bb8abd81" />    

<img width="932" height="60" alt="image" src="https://github.com/user-attachments/assets/aec2a7e0-ea7b-4e37-a3d7-525868cf77de" />    

<img width="714" height="60" alt="image" src="https://github.com/user-attachments/assets/bc99de4c-c9e2-4af6-970d-4439d2c737d2" />    

<img width="714" height="60" alt="image" src="https://github.com/user-attachments/assets/6641d540-a71c-41df-b0e2-cb61a71415e6" />    

Expected HPA output (after Metrics Server has a reading):
```
NAME         REFERENCE                      TARGETS   MINPODS   MAXPODS   REPLICAS   AGE
apache-hpa   Deployment/apache-deployment   2%/50%    1         5         1          30s
```

- `2%/50%` → current CPU is 2% of request; threshold is 50%
- `REPLICAS: 1` → currently running 1 pod, as defined in the Deployment

> ⏱️ It takes 15–60 seconds for the first real reading to appear. If you see `<unknown>/50%`, wait and check again.

---

### Step 3 — Inspect the HPA in Detail

```bash
kubectl describe hpa apache-hpa -n apache
```
<img width="1266" height="516" alt="image" src="https://github.com/user-attachments/assets/efdf40f4-20e2-41ab-8862-7157197f3de4" />     

Look for the `Events` section at the bottom — it logs every scaling decision HPA makes, including the reason and the formula values used. This is the first place to look when HPA isn't scaling as expected.

---

### Step 4 — Generate Load to Trigger Scale-Up

Open a second terminal. Run a load-generator pod that sends continuous HTTP requests to the Apache service:

```bash
kubectl run load-generator \
  --image=busybox:1.28 \
  --restart=Never \
  -n apache \
  -- /bin/sh -c "while true; do wget -q -O- http://apache-service.apache.svc.cluster.local; done"
```
<img width="979" height="116" alt="image" src="https://github.com/user-attachments/assets/99303aa7-5d53-4350-a8c4-038f5b46466c" />    

In your first terminal, watch the HPA react in real time:

```bash
# Watch HPA — observe TARGETS rising and REPLICAS increasing
kubectl get hpa apache-hpa -n apache -w
```

You should see output like:

```
NAME         REFERENCE                      TARGETS    MINPODS   MAXPODS   REPLICAS
apache-hpa   Deployment/apache-deployment   2%/50%     1         5         1
apache-hpa   Deployment/apache-deployment   85%/50%    1         5         1
apache-hpa   Deployment/apache-deployment   85%/50%    1         5         2
apache-hpa   Deployment/apache-deployment   60%/50%    1         5         2
apache-hpa   Deployment/apache-deployment   52%/50%    1         5         3
```
<img width="943" height="64" alt="image" src="https://github.com/user-attachments/assets/e887a234-2794-42f0-b6b2-4cec0c5d2230" />    

> 💡 **Scale-up is fast** (typically one HPA poll cycle, ~15–30 seconds). **Scale-down is intentionally slow** — by default, HPA waits 5 minutes of sustained low usage before scaling down. This prevents thrashing.

---

### Step 5 — Watch Pods Scale

```bash
kubectl get pods -n apache -w
```
<img width="732" height="87" alt="image" src="https://github.com/user-attachments/assets/fc1493ed-b683-4284-bf8d-82e24c77451c" />     

You'll see new pods transition from `Pending` → `ContainerCreating` → `Running` as HPA increases replicas.

---

### Step 6 — Stop the Load and Watch Scale-Down

Delete the load generator pod:

```bash
kubectl delete pod load-generator -n apache
```
<img width="699" height="44" alt="image" src="https://github.com/user-attachments/assets/0315f4e7-b007-433a-8b4c-d5df98e59ee1" />    

Keep watching the HPA:

```bash
kubectl get hpa apache-hpa -n apache -w
```
<img width="933" height="66" alt="image" src="https://github.com/user-attachments/assets/9c9fa551-bf9b-4743-af4c-3794221bdec1" />

The CPU metric will drop back to baseline. After ~5 minutes of sustained low usage, HPA will scale back down to `minReplicas: 1`. This delay is the **stabilization window** — it prevents premature scale-down during brief traffic lulls.

---

### Step 7 — Understand the Scaling Events

```bash
kubectl describe hpa apache-hpa -n apache
```
<img width="1265" height="364" alt="image" src="https://github.com/user-attachments/assets/99a25135-f43d-4c5d-a466-026c9392d28c" />    

The `Events` section will show something like:

```
Events:
  Normal  SuccessfulRescale  3m    horizontal-pod-autoscaler  New size: 3; reason: cpu resource utilization (percentage of request) above target
  Normal  SuccessfulRescale  1m    horizontal-pod-autoscaler  New size: 1; reason: All metrics below target
```

---

### Step 8 — Clean Up

```bash
kubectl delete namespace apache
```
<img width="565" height="38" alt="image" src="https://github.com/user-attachments/assets/31ac5f5c-3efb-4601-acf7-7e5feadf0f14" />

This removes the namespace and everything inside it: Deployment, Pods, Service, and HPA.

---

## Scaling Behavior — Scale-Up vs Scale-Down

HPA treats scale-up and scale-down asymmetrically by design.

| Behavior | Scale-Up | Scale-Down |
|---|---|---|
| **Speed** | Fast (~15–30s after metric crosses threshold) | Slow (5-minute stabilization window by default) |
| **Why** | Latency impact is immediate — you want to react quickly | Avoid thrashing — brief traffic dips shouldn't cause teardown |
| **Cooldown** | Configurable via `behavior.scaleUp.stabilizationWindowSeconds` | Configurable via `behavior.scaleDown.stabilizationWindowSeconds` (default: 300s) |

You can tune this with the `behavior` block (available in `autoscaling/v2`):

```yaml
spec:
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 60    # Wait only 60s before scaling down (default: 300)
      policies:
      - type: Pods
        value: 1                        # Remove at most 1 pod per period
        periodSeconds: 60
    scaleUp:
      stabilizationWindowSeconds: 0     # Scale up immediately (default: 0 — already fast)
      policies:
      - type: Pods
        value: 2                        # Add at most 2 pods per period
        periodSeconds: 15
```

> 💡 `stabilizationWindowSeconds` for scale-down is the most useful knob. Lower it in dev environments where you want fast teardown; keep it at 300s in production to absorb traffic spikes without thrashing.

---

## HPA in Production — What Changes

The manifests in this lab are intentionally minimal. In production:

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: apache-hpa
  namespace: apache
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: apache-deployment

  minReplicas: 2          # Never go below 2 for availability (not 1)
  maxReplicas: 20         # Set a sensible ceiling based on cluster capacity

  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 60    # 50 is aggressive; 60–70 leaves headroom without over-provisioning

  - type: Resource               # Also watch memory if your app is memory-bound
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 70

  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300
      policies:
      - type: Percent
        value: 25               # Scale down at most 25% of pods per minute
        periodSeconds: 60
    scaleUp:
      stabilizationWindowSeconds: 0
      policies:
      - type: Percent
        value: 100              # Allow doubling pod count per 15s during spikes
        periodSeconds: 15
```

**Other production considerations:**

- Set `minReplicas: 2` (or higher) so a single pod failure doesn't take the whole service down during the brief window before HPA reacts.
- Use `PodDisruptionBudget` alongside HPA to ensure a minimum number of pods stay up during node maintenance or rolling updates.
- Pin image tags — `httpd:latest` changes unpredictably. Use `httpd:2.4.59`.
- Set accurate CPU `requests` — if your requests are too low, HPA will think pods are over-utilized and scale unnecessarily. If too high, it will under-react. Profile your app first.

---

## HPA vs Manual Scaling vs VPA

| | Manual Scaling | HPA | VPA |
|---|---|---|---|
| **What it scales** | Pod count | Pod count | Pod CPU/memory requests |
| **Trigger** | You (`kubectl scale`) | Metric threshold | Historical resource usage |
| **Reaction time** | Immediate (you decide) | ~15–30s | On pod restart |
| **Best for** | Predictable, planned changes | Variable traffic workloads | Right-sizing resource requests |
| **Risk** | Human error, delayed reaction | Needs Metrics Server; thrashing if misconfigured | Causes pod restarts when adjusting requests |
| **Use in production** | For one-off changes only | ✅ Standard for stateless apps | As a complement to HPA, not a replacement |

> ⚠️ **HPA + VPA conflict:** Do not use both HPA (CPU/memory based) and VPA on the same Deployment. VPA changes `requests`, which changes what HPA measures as "100%", leading to unstable feedback loops. If you use both, configure HPA to scale on custom metrics (not CPU/memory) or use a tool like KEDA.

---

## Interview Q&A — Straight to the Point

**Q: What is HPA in Kubernetes?**
HPA (HorizontalPodAutoscaler) is a Kubernetes controller that automatically adjusts the number of pod replicas in a Deployment (or StatefulSet/ReplicaSet) based on observed metrics like CPU or memory utilization, keeping the metric close to a configured target.

---

**Q: What does HPA need to function?**
HPA requires the Metrics Server (or a custom metrics adapter) to be installed. Without it, the HPA controller can't retrieve current resource usage and reports `<unknown>` for the current metric value — it won't scale anything.

---

**Q: Why must `resources.requests.cpu` be set on the container?**
HPA calculates CPU utilization as `(actual CPU usage) / (requested CPU)`. If `requests.cpu` is not set, the denominator is undefined — Kubernetes can't compute a percentage, and HPA reports `unknown` and takes no action.

---

**Q: What is the HPA scaling formula?**
```
desiredReplicas = ceil( currentReplicas × ( currentMetricValue / desiredMetricValue ) )
```
If 1 pod uses 90% CPU and the target is 50%, HPA computes `ceil(1 × 90/50)` = 2 replicas.

---

**Q: Why is scale-down slower than scale-up?**
To prevent thrashing. A brief traffic drop shouldn't trigger pod teardown if traffic might spike again in seconds. The default stabilization window for scale-down is 300 seconds — HPA waits for 5 minutes of sustained low usage before reducing replicas.

---

**Q: What is `minReplicas` and why does it matter?**
It's the lower bound HPA will never go below, regardless of how low the metric drops. Setting `minReplicas: 1` means your app can be fully scaled down to a single pod. For production, set it to at least `2` so a single pod failure doesn't cause total downtime.

---

**Q: What is `maxReplicas` and why is it important?**
It's the hard ceiling on replica count. Without it, a misconfigured metric or a runaway load test could cause HPA to spin up thousands of pods, exhausting cluster capacity. Always set a reasonable upper bound based on your cluster size.

---

**Q: What is the difference between `autoscaling/v1` and `autoscaling/v2`?**
`v1` only supports CPU-based scaling with a single metric. `v2` supports multiple metrics simultaneously (CPU, memory, custom, external), fine-grained `behavior` tuning (stabilization windows, scale rates), and is the current standard. `v1` is effectively deprecated for any non-trivial use.

---

**Q: Can you use HPA and manually set replicas at the same time?**
Technically yes, but HPA will immediately override any manual change to `spec.replicas` on its next reconciliation cycle. If you need to override HPA temporarily, you must either delete the HPA or disable it. Treat the replica count as HPA-owned once an HPA is attached to a Deployment.

---

**Q: What happens if HPA can't reach the Metrics Server?**
HPA enters a degraded state and stops making scaling decisions. It retains the current replica count. This is a safe default — it won't scale down and cause an outage, but it also won't scale up during a spike. The HPA object will show a condition like `AbleToScale: False` with a reason explaining the failure.

---

**Q: What is the difference between `Utilization` and `AverageValue` as target types?**
- `Utilization` — expresses the target as a percentage of the pod's `requests`. Requires `requests` to be set.
- `AverageValue` — expresses the target as an absolute value per pod (e.g., `500m` CPU). Used when you want to reason in absolute terms rather than percentages.

---

## Common Mistakes & Gotchas

| Mistake | Why It's Wrong | Fix |
|---|---|---|
| No `resources.requests.cpu` on the container | HPA can't compute utilization — reports `<unknown>`, never scales | Always set CPU requests on any container targeted by HPA |
| Metrics Server not installed | `kubectl get hpa` shows `<unknown>/50%` forever | Install Metrics Server; verify with `kubectl top nodes` |
| Setting `minReplicas: 1` in production | A single pod failure causes total downtime for the brief period before HPA reacts | Use `minReplicas: 2` or higher for production workloads |
| `maxReplicas` set too high (or not set) | A bug or load spike can exhaust cluster resources | Set a realistic ceiling based on cluster capacity |
| `averageUtilization: 50` for a low-traffic app | At 2% idle CPU, any blip causes scaling. The formula fires when actual > target | For low-traffic apps, use 70–80%; match the threshold to your traffic profile |
| Using `autoscaling/v1` | Only CPU scaling, no behavior tuning, deprecated | Use `autoscaling/v2` |
| Using HPA + VPA both on CPU/memory | VPA changes requests, which shifts HPA's baseline — creates feedback loops | Don't combine HPA (CPU/memory) with VPA; use custom metrics with HPA if both are needed |
| Manually setting `replicas` on a Deployment that has an HPA | HPA overrides it on the next cycle | Let HPA own `spec.replicas`; don't set it manually |
| Not watching `kubectl describe hpa` when debugging | The Events section explains every scaling decision and failure | Always `describe` the HPA when scaling isn't behaving as expected |
| Expecting instant scale-down | Default stabilization window is 300 seconds | This is intentional; tune `behavior.scaleDown.stabilizationWindowSeconds` if needed |

---

## Files in This Lab

```
06-hpa/
├── apache/
│   ├── namespace.yml    ← Namespace for isolation
│   ├── deployment.yml   ← Apache httpd Deployment with CPU requests (required for HPA)
│   ├── service.yml      ← ClusterIP Service for internal pod access during load testing
│   └── hpa.yml          ← HPA targeting 50% average CPU, min 1, max 5 replicas
└── README.md            ← This file
```

---

## ✍️ Author

**[Himanshu Kumar](https://www.linkedin.com/in/h1manshu-kumar/)** - Learning by building, documenting, and sharing 🚀

---
<div align="center">

**Built while learning Kubernetes hands-on.**
*The best way to understand HPA is to generate real load, watch the metrics move, and see the pods appear.*

</div>
