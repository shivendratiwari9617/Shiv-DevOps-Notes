# Kubernetes YAML: From Basic to Advanced

A practical guide to writing Kubernetes manifests the way a production team does. It covers the techniques, the reasons behind them, and the common mistakes.

> Examples target Kubernetes 1.29 or newer. Replace image names, namespaces and domains with your own.
>
> **How to read this guide:** every manifest is followed by a table that explains each field or block, so you can see what each line does and why it is there.

---

## Table of Contents

1. [How to think about a manifest](#1-how-to-think-about-a-manifest)
2. [YAML rules that bite you](#2-yaml-rules-that-bite-you)
3. [Level 1 – Basics](#3-level-1--basics): Namespace, Pod, Labels
4. [Level 2 – Core workloads](#4-level-2--core-workloads): Deployment, Service, ConfigMap, Secret
5. [Level 3 – Production-ready Deployment](#5-level-3--production-ready-deployment): probes, resources, rollout, security
6. [Level 4 – Exposing and persisting](#6-level-4--exposing-and-persisting): Ingress, PVC, StatefulSet, Job, CronJob
7. [Level 5 – Scaling and availability](#7-level-5--scaling-and-availability): HPA, PDB, affinity, spread, priority
8. [Level 6 – Security and governance](#8-level-6--security-and-governance): RBAC, NetworkPolicy, quotas, Pod Security
9. [Level 7 – Advanced patterns](#9-level-7--advanced-patterns): init containers, sidecars, lifecycle, projected volumes, CRDs, admission policy, Gateway API
10. [Managing many manifests](#10-managing-many-manifests): Kustomize and Helm
11. [Validate before you apply](#11-validate-before-you-apply)
12. [Production checklist](#12-production-checklist)
13. [Troubleshooting cheatsheet](#13-troubleshooting-cheatsheet)

---

## 1. How to think about a manifest

Every Kubernetes object has the same four top-level keys:

```yaml
apiVersion: apps/v1        # API group/version that defines this kind
kind: Deployment           # What type of object
metadata:                  # Identity: name, namespace, labels, annotations
  name: web
spec:                      # DESIRED state (you write this)
# status:                  # OBSERVED state (the cluster writes this, never write it yourself)
```

| Field | What it does |
|---|---|
| `apiVersion` | Selects the API group and version that defines the `kind`. Core objects use `v1` (Pod, Service, ConfigMap). Workloads use `apps/v1`. Jobs use `batch/v1`. A wrong value gives `no matches for kind`. |
| `kind` | The object type. It decides which controller handles it and which `spec` fields are valid. |
| `metadata` | Identity of the object: `name` (unique per kind per namespace), `namespace`, `labels`, `annotations`. |
| `spec` | The desired state you declare. Its shape is different for every `kind`. |
| `status` | Written by the cluster to report what is really happening. Do not include it in files you apply. |

Kubernetes is declarative. You describe the desired state, and controllers reconcile the cluster toward it.

### Never write a manifest from memory

Use the cluster as your documentation. It always matches your cluster version.

```bash
# Find apiVersion/kind
kubectl api-resources | grep -i deployment

# Browse the schema of any field
kubectl explain deployment
kubectl explain deployment.spec.strategy
kubectl explain pod.spec.containers.livenessProbe --recursive

# Generate a starting skeleton, then edit it
kubectl create deployment web --image=nginx:1.27 --replicas=3 \
  --dry-run=client -o yaml > deployment.yaml

kubectl create configmap app-config --from-literal=LOG_LEVEL=info \
  --dry-run=client -o yaml > configmap.yaml
```

**Technique:** generate with `--dry-run=client -o yaml`, then remove the noise (`creationTimestamp: null`, `status: {}`) and add production fields.

### The relationships that matter

```
Deployment ──creates──▶ ReplicaSet ──creates──▶ Pods
                                                  ▲
Service ──selects by LABEL────────────────────────┘
Ingress ──routes to──▶ Service
HPA ──scales──▶ Deployment
```

Most Kubernetes bugs are **label/selector mismatches** or **port/name mismatches** between these objects. Keep that in mind throughout.

---

## 2. YAML rules that bite you

| Rule | Detail |
|---|---|
| Indentation | **2 spaces, never tabs.** Indentation defines structure. |
| Lists | Each item starts with `- `. Keys inside a list item align after the dash. |
| Maps | `key: value`. There must be a space after the colon. |
| Comments | `# comment` |
| Multiple objects | Separate with `---` in one file. |
| Strings | Quote anything ambiguous (see below). |

### Quote values that YAML would reinterpret

```yaml
env:
  - name: ENABLE_FEATURE
    value: "true"        # env values MUST be strings. true (unquoted) is a boolean and fails
  - name: PORT
    value: "8080"        # number → must be quoted
  - name: COUNTRY
    value: "NO"          # unquoted NO is boolean false in YAML 1.1
  - name: VERSION
    value: "1.10"        # unquoted becomes the number 1.1
```

| Unquoted value | YAML reads it as | Result |
|---|---|---|
| `true` / `false` / `yes` / `no` / `on` / `off` | Boolean | Rejected for env values, which must be strings. |
| `8080` | Integer | Rejected for env values, which must be strings. |
| `NO` | Boolean `false` (YAML 1.1) | The "Norway problem". The country code silently changes. |
| `1.10` | Float `1.1` | The trailing zero is lost. |

Rule of thumb: for anything that must be a string (env values, versions, label values, annotation values), quote it.

### Multi-line strings

```yaml
data:
  # | keeps newlines (use for scripts, config files)
  nginx.conf: |
    server {
      listen 80;
    }
  # > folds newlines into spaces (use for long sentences)
  description: >
    This is one long line
    written across many.
```

| Indicator | Behaviour |
|---|---|
| `\|` (literal) | Keeps every line break. Use it for scripts, config files and certificates. |
| `>` (folded) | Joins lines with spaces. Use it for long messages. |
| `\|-` / `>-` | Same, but strips the final newline. Use it when a trailing newline would break the value. |
| Indentation | The block's text must be indented more than its key. The extra indent is removed. |

### Lists of maps (the most common shape)

```yaml
containers:
  - name: app              # first container
    image: myapp:1.0.0
    ports:
      - containerPort: 8080
  - name: sidecar          # second container
    image: busybox:1.36
```

| Syntax | Meaning |
|---|---|
| `containers:` | A key whose value is a list. |
| `- name: app` | The dash starts a new list item. The item is a map, and its first key is `name`. |
| `image:` aligned under `name:` | Belongs to the **same** item. If it is aligned with the dash instead, it becomes a sibling key and the structure breaks. |
| `ports:` with its own `- containerPort` | A list nested inside the item. |

### Multi-document file

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: demo
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
  namespace: demo
```

| Part | Meaning |
|---|---|
| `---` | Separator between independent YAML documents. Each one is a separate Kubernetes object. |
| Order | `kubectl apply -f` applies them top to bottom, so put dependencies (Namespace, ConfigMap, ServiceAccount) first. |
| Both objects reference `demo` | The Namespace is created first, so the ConfigMap can be placed in it. |

> **Anchors and aliases (`&`, `*`, `<<`)** work inside a single YAML document, but they are fragile in Kubernetes tooling and not portable across `---` boundaries. Prefer Kustomize or Helm for reuse.

---

## 3. Level 1 – Basics

### 3.1 Namespace

Namespaces isolate environments or teams. Put one in every project.

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: shop
  labels:
    team: payments
    env: dev
```

| Field | What it does |
|---|---|
| `apiVersion: v1` | Namespace is a core object, so it uses the bare `v1` group. |
| `kind: Namespace` | A virtual partition of the cluster for isolating teams or environments. |
| `metadata.name` | Name of the namespace. Other objects refer to it with `metadata.namespace: shop`. Namespaces are cluster-scoped, so they have no `namespace` field themselves. |
| `metadata.labels` | Free-form tags. They are used for selection by NetworkPolicy, Pod Security and quotas, and for filtering (`kubectl get ns -l team=payments`). |

### 3.2 Pod

A Pod is the smallest deployable unit. You rarely create bare Pods in production because nothing restarts them if the node dies. Use them only for learning and debugging.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: hello
  namespace: shop
  labels:
    app: hello
spec:
  containers:
    - name: web
      image: nginx:1.27          # always pin a tag, never use :latest
      ports:
        - containerPort: 80
```

| Field | What it does |
|---|---|
| `metadata.namespace` | Which namespace the Pod lives in. If you omit it, `default` is used. |
| `metadata.labels.app` | The tag a Service or other selector uses to find this Pod. |
| `spec.containers` | A list of containers that run together in the Pod. They share network and can share volumes. At least one is required. |
| `containers[].name` | Container name, unique within the Pod. It is used in `kubectl logs <pod> -c <name>`. |
| `containers[].image` | Image to run. Pin an explicit tag. `:latest` makes deployments unpredictable. |
| `containers[].ports[].containerPort` | Documents the port the app listens on. It is informational only and does not open or block anything, but Services and probes can refer to it. |

```bash
kubectl apply -f pod.yaml
kubectl get pod hello -n shop -o wide
kubectl logs hello -n shop
kubectl exec -it hello -n shop -- sh
```

### 3.3 Labels, selectors, annotations

| | Purpose | Used by selectors? |
|---|---|---|
| **labels** | Identify and group objects | Yes |
| **annotations** | Non-identifying metadata (tool config, descriptions, URLs) | No |

Use the recommended standard labels so tooling and dashboards understand your objects:

```yaml
metadata:
  labels:
    app.kubernetes.io/name: checkout
    app.kubernetes.io/instance: checkout-prod
    app.kubernetes.io/version: "1.4.2"
    app.kubernetes.io/component: api
    app.kubernetes.io/part-of: shop
    app.kubernetes.io/managed-by: kustomize
  annotations:
    owner: payments-team@example.com
    runbook: https://wiki.example.com/runbooks/checkout
```

| Label or annotation | Meaning |
|---|---|
| `app.kubernetes.io/name` | The application name (`checkout`). |
| `app.kubernetes.io/instance` | A unique name for this installation of the app (`checkout-prod`), so you can run several copies. |
| `app.kubernetes.io/version` | Current application version. Quote it so YAML keeps it a string. |
| `app.kubernetes.io/component` | Role within the architecture (`api`, `worker`, `db`). |
| `app.kubernetes.io/part-of` | The larger system this belongs to. |
| `app.kubernetes.io/managed-by` | The tool that manages the object (`helm`, `kustomize`, `argocd`). |
| `annotations.owner`, `runbook` | Human and tool metadata. They are not selectable, and they allow larger values than labels. |

---

## 4. Level 2 – Core workloads

### 4.1 Deployment

A Deployment manages stateless apps, giving you replicas, rolling updates and rollback.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  namespace: shop
  labels:
    app.kubernetes.io/name: web
spec:
  replicas: 3
  selector:                       # which Pods this Deployment owns
    matchLabels:
      app.kubernetes.io/name: web
  template:                       # the Pod blueprint
    metadata:
      labels:
        app.kubernetes.io/name: web   # MUST match selector.matchLabels
    spec:
      containers:
        - name: web
          image: nginx:1.27
          ports:
            - name: http          # named port, so Services can refer to it by name
              containerPort: 80
```

| Field | What it does |
|---|---|
| `metadata.name` / `namespace` | Identity of the Deployment. Child ReplicaSets and Pods get names derived from it. |
| `spec.replicas` | Desired number of identical Pods. The controller creates or deletes Pods to match it. |
| `spec.selector.matchLabels` | The rule the Deployment uses to find the Pods it owns. It is **immutable** after creation. |
| `spec.template` | The Pod blueprint. Every Pod the Deployment creates is stamped from it. Changing anything in it triggers a rolling update. |
| `template.metadata.labels` | Labels put on every Pod. They must include everything in `selector.matchLabels`, or the API rejects the object. |
| `template.spec.containers` | Same container list as in a bare Pod. |
| `ports[].name` | Gives the port a name (max 15 characters) so a Service can use `targetPort: http` and survive port number changes. |
| `ports[].containerPort` | The port the app listens on inside the container. |

**Critical rule:** `spec.selector.matchLabels` must be a subset of `spec.template.metadata.labels`. The selector is **immutable** after creation, so choose it carefully. Do not put changing labels such as a version in the selector.

### 4.2 Service

A Service gives Pods a stable virtual IP and DNS name, and load-balances across them.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web
  namespace: shop
spec:
  type: ClusterIP                 # default; internal only
  selector:
    app.kubernetes.io/name: web   # must match the Pod labels
  ports:
    - name: http
      port: 80                    # port the Service exposes
      targetPort: http            # container port (by name or number)
      protocol: TCP
```

| Field | What it does |
|---|---|
| `spec.type` | How the Service is exposed. `ClusterIP` is internal only and is the default. |
| `spec.selector` | Label query that picks the backend Pods. It must match the **Pod** labels, not the Deployment labels. Matching Pods become the Service's endpoints. |
| `ports[].name` | Label for the port. It is required when a Service has more than one port. |
| `ports[].port` | The port clients call on the Service (`web:80`). |
| `ports[].targetPort` | The port on the Pod that traffic is forwarded to. It can be a number or a named container port. If omitted, it defaults to `port`. |
| `ports[].protocol` | `TCP` (default), `UDP` or `SCTP`. |

| Type | Use |
|---|---|
| `ClusterIP` | Internal traffic. This is the default, and what you want behind an Ingress. |
| `NodePort` | Opens a port on every node (30000–32767). Mostly for testing. |
| `LoadBalancer` | Provisions a cloud load balancer. |
| `ExternalName` | DNS CNAME to an external host. |
| `clusterIP: None` | **Headless**. Returns Pod IPs directly (used by StatefulSets). |

DNS name inside the cluster: `web.shop.svc.cluster.local` (or just `web` from within the `shop` namespace).

Debug tip: `kubectl get endpoints web -n shop`. An empty endpoint list means the selector doesn't match any Pod.

### 4.3 ConfigMap

Non-secret configuration, kept separate from the image.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: web-config
  namespace: shop
data:
  LOG_LEVEL: "info"
  FEATURE_X: "true"
  app.properties: |
    cache.ttl=60
    retries=3
```

| Field | What it does |
|---|---|
| `data` | Map of string keys to string values. Keys become env var names or file names, depending on how you consume the ConfigMap. |
| `LOG_LEVEL: "info"` | A simple key-value setting. Quote values so YAML keeps them strings. |
| `app.properties: \|` | A whole file stored under one key. The `\|` block keeps newlines. When mounted as a volume, this key becomes a file named `app.properties`. |
| `binaryData` (not shown) | Same idea as `data`, but for base64 binary content. |

### 4.4 Secret

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: web-secret
  namespace: shop
type: Opaque
stringData:                      # plain text here; the API server stores it base64-encoded
  DB_PASSWORD: "change-me"
```

| Field | What it does |
|---|---|
| `type: Opaque` | Generic secret. Other types give the key names and format a meaning: `kubernetes.io/tls` (needs `tls.crt` and `tls.key`), `kubernetes.io/dockerconfigjson` (registry login), `kubernetes.io/basic-auth`. |
| `stringData` | Write-only convenience field. You supply plain text and the API server base64-encodes it into `data`. |
| `data` (not shown) | The stored form. You must base64-encode values yourself if you use it. |

> **Base64 is not encryption.** Never commit real secrets to Git. Use Sealed Secrets, External Secrets Operator, SOPS, or a cloud secret manager (see Level 7). Enable encryption at rest on the cluster.

### 4.5 Consuming config in a Pod

```yaml
spec:
  containers:
    - name: web
      image: myorg/web:1.4.2

      # (a) Single keys as env vars
      env:
        - name: LOG_LEVEL
          valueFrom:
            configMapKeyRef:
              name: web-config
              key: LOG_LEVEL
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: web-secret
              key: DB_PASSWORD
        # Downward API: expose Pod metadata to the app
        - name: POD_NAME
          valueFrom:
            fieldRef:
              fieldPath: metadata.name
        - name: POD_IP
          valueFrom:
            fieldRef:
              fieldPath: status.podIP

      # (b) Whole ConfigMap/Secret as env vars
      envFrom:
        - configMapRef:
            name: web-config
        - secretRef:
            name: web-secret

      # (c) Mount as files
      volumeMounts:
        - name: config
          mountPath: /etc/web
          readOnly: true
  volumes:
    - name: config
      configMap:
        name: web-config
        items:
          - key: app.properties
            path: app.properties
```

| Block | What it does |
|---|---|
| `env[].valueFrom.configMapKeyRef` | Sets one env var from one key of a ConfigMap. `name` is the ConfigMap and `key` is the entry. |
| `env[].valueFrom.secretKeyRef` | Same, but from a Secret. |
| `env[].valueFrom.fieldRef` | Downward API. It injects Pod metadata or status (`metadata.name`, `status.podIP`, `spec.nodeName`) into the container. |
| `envFrom` | Imports **every** key of a ConfigMap or Secret as env vars. It is shorter, but names are not controlled and conflicts are silent. |
| `volumeMounts[].name` | Must match a name in `spec.volumes`. This is the link between the two lists. |
| `volumeMounts[].mountPath` | Directory inside the container where the volume appears. |
| `volumeMounts[].readOnly` | Prevents the app from writing to the mount. |
| `volumes[].configMap` | Declares the volume's source. Each key becomes a file. |
| `volumes[].configMap.items` | Optional. Mounts only the listed keys, and `path` sets the file name. Without `items`, all keys are mounted. |

| Method | Updates live when the ConfigMap changes? |
|---|---|
| Environment variables | **No.** Requires a Pod restart. |
| Mounted volume | Yes, after a short delay. Not true for `subPath` mounts. |

Technique: to force a rollout when config changes, add a checksum annotation to the Pod template (Helm does this with `sha256sum`), or use Kustomize's `configMapGenerator`, which adds a hash suffix to the name.

---

## 5. Level 3 – Production-ready Deployment

This is the manifest you actually ship. Each section is explained below.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: checkout
  namespace: shop
  labels:
    app.kubernetes.io/name: checkout
spec:
  replicas: 3
  revisionHistoryLimit: 5              # how many old ReplicaSets to keep for rollback
  progressDeadlineSeconds: 300         # mark rollout failed if no progress in 5 min
  selector:
    matchLabels:
      app.kubernetes.io/name: checkout
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 25%                    # extra Pods allowed during update
      maxUnavailable: 0                # never drop below desired capacity
  template:
    metadata:
      labels:
        app.kubernetes.io/name: checkout
        app.kubernetes.io/version: "1.4.2"
    spec:
      serviceAccountName: checkout
      automountServiceAccountToken: false   # only enable if the app calls the K8s API
      terminationGracePeriodSeconds: 45
      securityContext:                      # Pod-level
        runAsNonRoot: true
        runAsUser: 10001
        runAsGroup: 10001
        fsGroup: 10001
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: checkout
          image: registry.example.com/shop/checkout:1.4.2   # pin a tag, or better, a digest
          imagePullPolicy: IfNotPresent
          ports:
            - name: http
              containerPort: 8080
          envFrom:
            - configMapRef:
                name: checkout-config
          env:
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: checkout-secret
                  key: DB_PASSWORD
          resources:
            requests:                  # used for SCHEDULING
              cpu: 250m
              memory: 256Mi
            limits:                    # enforced at RUNTIME
              memory: 512Mi            # (CPU limit intentionally omitted; see note below)
          startupProbe:                # gives slow-starting apps time to boot
            httpGet: { path: /healthz, port: http }
            periodSeconds: 5
            failureThreshold: 30       # 30 x 5s = up to 150s to start
          readinessProbe:              # gates traffic from the Service
            httpGet: { path: /ready, port: http }
            periodSeconds: 5
            timeoutSeconds: 2
            failureThreshold: 3
          livenessProbe:               # restarts the container if it is hung
            httpGet: { path: /healthz, port: http }
            periodSeconds: 10
            timeoutSeconds: 2
            failureThreshold: 3
          lifecycle:
            preStop:                   # let the LB deregister before shutdown
              exec:
                command: ["sh", "-c", "sleep 10"]
          securityContext:             # Container-level
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
          volumeMounts:
            - name: tmp
              mountPath: /tmp
      volumes:
        - name: tmp
          emptyDir: {}                 # writable scratch space, since the root FS is read-only
```

| Field | What it does |
|---|---|
| `revisionHistoryLimit` | How many old ReplicaSets are kept. They are what `kubectl rollout undo` rolls back to. |
| `progressDeadlineSeconds` | If a rollout makes no progress in this time, it is marked failed (`kubectl rollout status` exits non-zero), which is useful for CI. |
| `strategy.type: RollingUpdate` | Replace Pods gradually. The alternative, `Recreate`, kills all old Pods first and causes downtime. |
| `rollingUpdate.maxSurge` | How many extra Pods may exist above `replicas` during the update. |
| `rollingUpdate.maxUnavailable` | How many Pods may be missing during the update. `0` means capacity never drops. |
| `template.metadata.labels` | Pod labels. A changing label like `version` is fine here but must **not** be in `selector`. |
| `serviceAccountName` | The identity the Pod uses to call the Kubernetes API or cloud APIs. Use one per app. |
| `automountServiceAccountToken: false` | Does not mount an API token into the Pod, which reduces damage if the app is compromised. |
| `terminationGracePeriodSeconds` | Time between `SIGTERM` and forced `SIGKILL`. It must cover `preStop` plus draining. |
| `spec.securityContext` | Pod-level security settings that apply to all containers. |
| `runAsNonRoot` / `runAsUser` / `runAsGroup` | Run as an unprivileged user. `runAsNonRoot` makes the kubelet refuse to start a root image. |
| `fsGroup` | Group ID applied to mounted volumes so the non-root user can write to them. |
| `seccompProfile: RuntimeDefault` | Applies the runtime's default syscall filter. |
| `image` / `imagePullPolicy` | What to run, and when to pull it. `IfNotPresent` uses a cached image. With a pinned tag this is safe. |
| `ports[].name` / `containerPort` | Named port used by probes (`port: http`) and Services. |
| `envFrom` / `env` | Bulk config from a ConfigMap, and one secret value from a Secret. |
| `resources.requests` | What the scheduler reserves. It is also the base for HPA percentages. |
| `resources.limits` | The runtime ceiling. Exceeding memory kills the container. |
| `startupProbe` | Gives a slow app time to boot. `periodSeconds x failureThreshold` is the maximum start time. |
| `readinessProbe` | Decides whether the Pod receives Service traffic. |
| `livenessProbe` | Decides whether the container is restarted. |
| `probe.periodSeconds` / `timeoutSeconds` / `failureThreshold` | How often to probe, how long to wait for a response, and how many consecutive failures count as a failed probe. |
| `lifecycle.preStop` | Runs before `SIGTERM`. The sleep lets load balancers stop sending new requests. |
| `containers[].securityContext` | Per-container hardening: no privilege escalation, read-only root filesystem, no Linux capabilities. |
| `volumeMounts` / `volumes.emptyDir` | A temporary writable directory (needed because the root filesystem is read-only). It is deleted with the Pod. |

### 5.1 Requests vs limits

| | Meaning | If exceeded |
|---|---|---|
| `requests` | Guaranteed minimum. The scheduler uses it to place the Pod. | n/a |
| `limits.memory` | Hard cap | Container is **OOMKilled** |
| `limits.cpu` | Throttling cap | Container is **throttled** (slow, not killed) |

Guidance:

- **Always set memory requests and limits.** Memory is not compressible.
- Set `requests.memory == limits.memory` for predictable behaviour (QoS `Guaranteed` needs this for CPU as well).
- Many teams set a CPU request but **no CPU limit**, to avoid needless throttling. Follow your platform policy.
- Units: `cpu: 500m` is half a core. `memory: 256Mi` is a mebibyte unit (`256M` is different).
- Measure first with `kubectl top pod` or Prometheus, then tune.

QoS classes (derived automatically):

| Class | Condition | Eviction order |
|---|---|---|
| Guaranteed | requests == limits for CPU and memory in every container | Last |
| Burstable | at least one request or limit set | Middle |
| BestEffort | nothing set | First |

### 5.2 The three probes

| Probe | Question it answers | On failure |
|---|---|---|
| `startupProbe` | Has the app finished booting? | Container restarted. Other probes are disabled until it passes. |
| `readinessProbe` | Can it take traffic *now*? | Pod removed from Service endpoints (no restart). |
| `livenessProbe` | Is it deadlocked or stuck? | Container restarted. |

Probe types:

```yaml
httpGet:   { path: /ready, port: http }                 # most common
tcpSocket: { port: 5432 }                               # for non-HTTP services
exec:      { command: ["pg_isready", "-U", "postgres"] }
grpc:      { port: 9090 }                               # native gRPC health check
```

| Handler | How it decides success |
|---|---|
| `httpGet` | HTTP status 200–399 from `path` on `port`. |
| `tcpSocket` | The TCP connection to `port` opens. |
| `exec` | The command exits with code 0 inside the container. |
| `grpc` | The gRPC Health Checking Protocol returns `SERVING`. |

Pitfalls:

- **Do not check dependencies (DB, other services) in the liveness probe.** A DB outage would restart every Pod and make things worse. Use readiness for that, or skip it.
- Liveness without a startup probe on a slow app causes a restart loop. Add a `startupProbe`.
- Too aggressive `timeoutSeconds` or `failureThreshold` leads to flapping under load.

### 5.3 Zero-downtime rollouts

Combine these four:

1. `maxUnavailable: 0` and `maxSurge: 25%` (or 1).
2. A correct `readinessProbe`, so new Pods get no traffic until ready.
3. `preStop: sleep` plus `terminationGracePeriodSeconds`. Endpoint removal and SIGTERM race each other, so the sleep gives load balancers time to drain.
4. The app handles `SIGTERM` gracefully (finishes in-flight requests).

```bash
kubectl rollout status deployment/checkout -n shop
kubectl rollout history deployment/checkout -n shop
kubectl rollout undo deployment/checkout -n shop
kubectl rollout restart deployment/checkout -n shop
```

### 5.4 Images

```yaml
image: registry.example.com/shop/checkout:1.4.2          # OK: immutable tag
image: registry.example.com/shop/checkout@sha256:ab12... # BEST: immutable digest
image: nginx:latest                                      # BAD: unpredictable
imagePullSecrets:                                        # under spec.template.spec, for private registries
  - name: regcred
```

| Form | Meaning |
|---|---|
| `repo/name:1.4.2` | Tag reference. It is readable, but a tag can be re-pushed to point at different content. |
| `repo/name@sha256:...` | Digest reference. It always resolves to the exact same bytes. |
| `:latest` or no tag | Moves over time, so two Pods may run different code. Avoid it. |
| `imagePullSecrets[].name` | Name of a `kubernetes.io/dockerconfigjson` Secret with registry credentials. |

### 5.5 SecurityContext essentials

| Setting | Why |
|---|---|
| `runAsNonRoot: true` | Refuses to start if the image runs as root. |
| `allowPrivilegeEscalation: false` | Blocks setuid-style escalation. |
| `readOnlyRootFilesystem: true` | An attacker cannot write to the container filesystem. Mount `emptyDir` where writes are needed. |
| `capabilities.drop: [ALL]` | Remove all Linux capabilities and add back only what you need. |
| `seccompProfile: RuntimeDefault` | Filters dangerous syscalls. |

This set satisfies the **restricted** Pod Security Standard (Level 6).

---

## 6. Level 4 – Exposing and persisting

### 6.1 Ingress (HTTP/HTTPS routing)

Requires an Ingress controller (NGINX, Traefik, AWS ALB, and so on).

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: checkout
  namespace: shop
  annotations:
    nginx.ingress.kubernetes.io/proxy-body-size: "10m"
    cert-manager.io/cluster-issuer: letsencrypt-prod   # auto TLS via cert-manager
spec:
  ingressClassName: nginx
  tls:
    - hosts: [shop.example.com]
      secretName: shop-tls                              # cert-manager creates this
  rules:
    - host: shop.example.com
      http:
        paths:
          - path: /api/checkout
            pathType: Prefix                            # Prefix | Exact | ImplementationSpecific
            backend:
              service:
                name: checkout
                port:
                  name: http
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web
                port:
                  number: 80
```

| Field | What it does |
|---|---|
| `annotations` | Settings for the controller or add-ons. They are controller-specific. Here: a body-size limit for NGINX, and a cert-manager issuer that obtains the TLS certificate. |
| `spec.ingressClassName` | Which Ingress controller handles this object. Without it, the object may be ignored. |
| `tls[].hosts` | Hostnames covered by the certificate. |
| `tls[].secretName` | Secret of type `kubernetes.io/tls` holding the certificate and key. cert-manager creates it here. |
| `rules[].host` | Match requests by `Host` header. Omit it to match all hosts. |
| `http.paths[].path` | URL path to match. |
| `pathType: Prefix` | Matches by path segments (`/api/checkout` also matches `/api/checkout/x`). `Exact` matches only the identical path. `ImplementationSpecific` leaves it to the controller. |
| `backend.service.name` | The Service to send traffic to. It must be in the same namespace as the Ingress. |
| `backend.service.port` | The Service port, given either by `name` or by `number`. |
| Path order | When paths overlap, the longest match wins, so `/` acts as the catch-all. |

### 6.2 PersistentVolumeClaim

Request storage declaratively. A StorageClass provisions the actual volume.

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: uploads
  namespace: shop
spec:
  accessModes: ["ReadWriteOnce"]     # RWO: one node. RWX: many nodes (needs NFS/EFS/Azure Files)
  storageClassName: standard         # check: kubectl get storageclass
  resources:
    requests:
      storage: 10Gi
```

| Field | What it does |
|---|---|
| `accessModes` | How the volume may be mounted. `ReadWriteOnce` (one node), `ReadOnlyMany`, `ReadWriteMany` (many nodes, needs a shared filesystem), `ReadWriteOncePod` (one Pod). |
| `storageClassName` | Which StorageClass provisions the disk (type, speed, provider). Omit it for the cluster default. `""` means no dynamic provisioning. |
| `resources.requests.storage` | The size requested. It can usually be expanded later, but not shrunk. |

Mount in a Pod:

```yaml
volumes:
  - name: uploads
    persistentVolumeClaim:
      claimName: uploads
containers:
  - name: app
    volumeMounts:
      - name: uploads
        mountPath: /var/uploads
```

| Field | What it does |
|---|---|
| `volumes[].name` | Local name for the volume within the Pod. |
| `persistentVolumeClaim.claimName` | The PVC to attach. It must exist in the same namespace. |
| `volumeMounts[].name` | Refers to the volume name above. |
| `volumeMounts[].mountPath` | Where the disk appears inside the container. |

### 6.3 StatefulSet (databases, queues, anything needing stable identity)

You get stable Pod names (`db-0`, `db-1`), ordered start-up, and **one PVC per Pod** through `volumeClaimTemplates`.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: db                    # headless service, required by StatefulSet
  namespace: shop
spec:
  clusterIP: None
  selector:
    app.kubernetes.io/name: db
  ports:
    - name: pg
      port: 5432
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: db
  namespace: shop
spec:
  serviceName: db             # must reference the headless Service
  replicas: 3
  podManagementPolicy: OrderedReady     # or Parallel
  updateStrategy:
    type: RollingUpdate
    rollingUpdate:
      partition: 0            # raise to canary: only Pods with ordinal >= partition update
  selector:
    matchLabels:
      app.kubernetes.io/name: db
  template:
    metadata:
      labels:
        app.kubernetes.io/name: db
    spec:
      terminationGracePeriodSeconds: 60
      containers:
        - name: postgres
          image: postgres:16
          ports:
            - name: pg
              containerPort: 5432
          env:
            - name: PGDATA
              value: /var/lib/postgresql/data/pgdata
          volumeMounts:
            - name: data
              mountPath: /var/lib/postgresql/data
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        storageClassName: standard
        resources:
          requests:
            storage: 20Gi
```

| Field | What it does |
|---|---|
| Headless `Service` (`clusterIP: None`) | Creates no virtual IP. DNS returns the individual Pod addresses, which gives every Pod its own stable name (`db-0.db...`). |
| `serviceName` | Links the StatefulSet to its headless Service. It is required. |
| `replicas` | Number of Pods, named `db-0`, `db-1`, `db-2`. |
| `podManagementPolicy` | `OrderedReady` starts Pods one at a time, in order. `Parallel` starts them together. |
| `updateStrategy.rollingUpdate.partition` | Only Pods with an ordinal greater than or equal to this number are updated. Start high and lower it to do a canary rollout. |
| `selector` / `template.metadata.labels` | Same ownership rule as a Deployment. |
| `terminationGracePeriodSeconds` | Longer than usual, so a database can flush and shut down cleanly. |
| `env.PGDATA` | Moves the data directory to a subfolder, because a fresh volume root contains `lost+found` and Postgres refuses to start there. |
| `volumeMounts[].name: data` | Mounts the claim created from the template below. |
| `volumeClaimTemplates` | A PVC blueprint. Each Pod gets its **own** PVC (`data-db-0`, `data-db-1`...), which stays attached to the same Pod after a restart. |
| PVC retention | Deleting a StatefulSet does **not** delete its PVCs, so data is protected. Clean them up deliberately. |

Stable DNS per Pod: `db-0.db.shop.svc.cluster.local`.

> In production, prefer a managed database or a purpose-built operator (CloudNativePG, Percona, Strimzi) over a hand-rolled StatefulSet.

### 6.4 Job (run-to-completion)

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: db-migrate
  namespace: shop
spec:
  backoffLimit: 3                    # retries before the Job is marked failed
  activeDeadlineSeconds: 600         # hard time limit
  ttlSecondsAfterFinished: 3600      # auto-clean after 1 hour
  completions: 1
  parallelism: 1
  template:
    spec:
      restartPolicy: Never           # Jobs must use Never or OnFailure
      containers:
        - name: migrate
          image: registry.example.com/shop/checkout:1.4.2
          command: ["./migrate", "up"]
```

| Field | What it does |
|---|---|
| `backoffLimit` | Number of retries (Pod re-creations) before the Job is marked failed. |
| `activeDeadlineSeconds` | Maximum total run time. After that the Job is terminated. |
| `ttlSecondsAfterFinished` | Deletes the finished Job and its Pods automatically after this many seconds. |
| `completions` | How many successful Pod runs are needed in total. |
| `parallelism` | How many Pods may run at the same time. |
| `template.spec.restartPolicy` | `Never` creates a new Pod after a failure. `OnFailure` restarts the container in the same Pod. `Always` is not allowed for Jobs. |
| `command` | Overrides the image's `ENTRYPOINT`. (`args` overrides `CMD`.) |

### 6.5 CronJob

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: nightly-report
  namespace: shop
spec:
  schedule: "0 2 * * *"              # 02:00 daily
  timeZone: "Asia/Kolkata"           # K8s 1.27+; default is the controller's timezone (usually UTC)
  concurrencyPolicy: Forbid          # Allow | Forbid | Replace
  startingDeadlineSeconds: 300       # skip if it could not start within 5 minutes of schedule
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 3
  jobTemplate:
    spec:
      backoffLimit: 2
      ttlSecondsAfterFinished: 86400
      template:
        spec:
          restartPolicy: OnFailure
          containers:
            - name: report
              image: registry.example.com/shop/report:2.0.1
```

| Field | What it does |
|---|---|
| `schedule` | Standard cron: minute, hour, day-of-month, month, day-of-week. `0 2 * * *` means 02:00 every day. |
| `timeZone` | IANA zone for the schedule. Without it the controller's timezone is used, usually UTC. |
| `concurrencyPolicy` | What happens if the previous run is still going: `Allow` runs both, `Forbid` skips the new run, `Replace` kills the old run. |
| `startingDeadlineSeconds` | If a run could not start within this time of its schedule, it is counted as missed and skipped. |
| `successfulJobsHistoryLimit` / `failedJobsHistoryLimit` | How many finished Jobs to keep for inspecting logs. |
| `jobTemplate.spec` | A normal Job spec that is created on each tick. The fields from the Job table above apply here. |

---

## 7. Level 5 – Scaling and availability

### 7.1 HorizontalPodAutoscaler (autoscaling/v2)

Requires metrics-server and CPU/memory **requests** on the Pods, because utilization is a percentage of the request.

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: checkout
  namespace: shop
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: checkout
  minReplicas: 3
  maxReplicas: 20
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: 80
  behavior:                          # tune flapping
    scaleUp:
      stabilizationWindowSeconds: 0
      policies:
        - type: Percent
          value: 100
          periodSeconds: 60
    scaleDown:
      stabilizationWindowSeconds: 300  # wait 5 minutes before scaling down
      policies:
        - type: Pods
          value: 2
          periodSeconds: 60
```

| Field | What it does |
|---|---|
| `apiVersion: autoscaling/v2` | The current HPA API. It supports multiple metrics and `behavior`. |
| `scaleTargetRef` | The workload to scale (kind, name, apiVersion). It must be a scalable resource such as a Deployment or StatefulSet. |
| `minReplicas` / `maxReplicas` | Lower and upper bounds. `minReplicas` is your baseline capacity and `maxReplicas` is your cost and safety ceiling. |
| `metrics[].type: Resource` | Scale on CPU or memory as reported by metrics-server. Other types: `Pods`, `Object`, `External` (custom or queue metrics). |
| `target.type: Utilization` | The target is a percentage of the Pod's **request**. So requests must be set. `AverageValue` uses an absolute number instead. |
| `averageUtilization` | Desired average across Pods. The HPA computes `desired = current x (currentUtilization / target)`. With several metrics, the highest result wins. |
| `behavior.scaleUp` / `scaleDown` | Rate limits for each direction. |
| `stabilizationWindowSeconds` | The HPA looks at the recommendations over this window and picks the safest one. A longer window stops flapping. |
| `policies[]` | Limits how fast to change: `Percent` (as a share of current replicas) or `Pods` (absolute), per `periodSeconds`. |

**Technique:** when using an HPA, **omit `spec.replicas`** from the Deployment manifest (or the next `apply` resets the replica count).

For event-driven scaling (queue depth, Kafka lag, cron schedule), use **KEDA** (`ScaledObject`).

### 7.2 PodDisruptionBudget

Protects availability during *voluntary* disruptions (node drains, cluster upgrades).

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: checkout
  namespace: shop
spec:
  maxUnavailable: 1                  # or minAvailable: 2 (use only one of the two)
  selector:
    matchLabels:
      app.kubernetes.io/name: checkout
```

| Field | What it does |
|---|---|
| `maxUnavailable` | The most Pods that may be down at once because of a voluntary disruption. It accepts a number or a percentage. |
| `minAvailable` | The opposite way to say the same thing: the fewest Pods that must stay up. Use only one of the two. |
| `selector.matchLabels` | Which Pods the budget protects. It must match the workload's Pod labels. |
| Scope | It applies to *voluntary* evictions (drain, upgrades). It does not stop node crashes or OOM kills. |

> A PDB with `minAvailable` equal to `replicas` blocks node drains forever. Leave headroom.

### 7.3 Scheduling controls

Add these under `spec.template.spec`.

**nodeSelector**, the simple option:

```yaml
nodeSelector:
  node.kubernetes.io/instance-type: m5.large
```

`nodeSelector` is a map of node labels. The Pod can only run on nodes that carry **all** of them. It is exact match only.

**Node affinity**, the expressive option:

```yaml
affinity:
  nodeAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:     # HARD rule
      nodeSelectorTerms:
        - matchExpressions:
            - key: topology.kubernetes.io/zone
              operator: In
              values: ["ap-south-1a", "ap-south-1b"]
    preferredDuringSchedulingIgnoredDuringExecution:    # SOFT rule
      - weight: 50
        preference:
          matchExpressions:
            - key: workload
              operator: In
              values: ["general"]
```

| Field | What it does |
|---|---|
| `requiredDuringSchedulingIgnoredDuringExecution` | **Hard** rule. If no node matches, the Pod stays `Pending`. "IgnoredDuringExecution" means already running Pods are not evicted if labels change later. |
| `preferredDuringSchedulingIgnoredDuringExecution` | **Soft** rule. The scheduler tries to honour it but will place the Pod elsewhere if needed. |
| `nodeSelectorTerms[]` | A list of terms. Terms are ORed. Expressions inside one term are ANDed. |
| `matchExpressions[].key` | The node label to test. |
| `operator` | `In`, `NotIn`, `Exists`, `DoesNotExist`, `Gt`, `Lt`. |
| `values` | The values to compare against. |
| `weight` (1–100) | For soft rules, how much this preference counts when scoring nodes. |

**Pod anti-affinity**, to spread replicas across nodes:

```yaml
affinity:
  podAntiAffinity:
    preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 100
        podAffinityTerm:
          topologyKey: kubernetes.io/hostname
          labelSelector:
            matchLabels:
              app.kubernetes.io/name: checkout
```

| Field | What it does |
|---|---|
| `podAntiAffinity` | Repels this Pod from other Pods. (`podAffinity` attracts instead, for example to co-locate with a cache.) |
| `preferred...` / `weight` | Soft rule. Use `required...` to forbid sharing a node entirely, at the risk of `Pending` Pods. |
| `labelSelector` | Which *other* Pods to stay away from. Here: Pods of the same app. |
| `topologyKey` | The node label that defines "same place". `kubernetes.io/hostname` means same node. `topology.kubernetes.io/zone` means same zone. |

**Topology spread constraints**, the modern, preferred way to spread:

```yaml
topologySpreadConstraints:
  - maxSkew: 1
    topologyKey: topology.kubernetes.io/zone
    whenUnsatisfiable: DoNotSchedule      # or ScheduleAnyway
    labelSelector:
      matchLabels:
        app.kubernetes.io/name: checkout
  - maxSkew: 1
    topologyKey: kubernetes.io/hostname
    whenUnsatisfiable: ScheduleAnyway
    labelSelector:
      matchLabels:
        app.kubernetes.io/name: checkout
```

| Field | What it does |
|---|---|
| `maxSkew` | The largest allowed difference in Pod count between the fullest and emptiest domain. `1` means as even as possible. |
| `topologyKey` | The node label that defines a domain (zone, node, rack). |
| `whenUnsatisfiable` | `DoNotSchedule` is a hard rule (the Pod stays Pending). `ScheduleAnyway` is soft (it only influences scoring). |
| `labelSelector` | Which Pods are counted when measuring the spread. |
| Two entries | They are ANDed. This example spreads evenly across zones (hard) and across nodes (soft). |

**Taints and tolerations**, to dedicate nodes:

```bash
kubectl taint nodes gpu-node-1 dedicated=gpu:NoSchedule
```

```yaml
tolerations:
  - key: dedicated
    operator: Equal
    value: gpu
    effect: NoSchedule
```

| Part | What it does |
|---|---|
| `kubectl taint nodes <node> key=value:Effect` | Marks the node so ordinary Pods are repelled from it. |
| Effect `NoSchedule` | New Pods without a matching toleration are not scheduled there. `PreferNoSchedule` is soft. `NoExecute` also evicts running Pods. |
| `tolerations[].key` / `value` | Must match the taint's key and value. |
| `operator` | `Equal` compares the value. `Exists` matches on the key alone. |
| `effect` | Must match the taint's effect (or be omitted to match all effects). |

> A toleration only *permits* scheduling on a tainted node. Pair it with `nodeSelector` or affinity to *force* it there.

### 7.4 PriorityClass

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: business-critical
value: 100000
globalDefault: false
preemptionPolicy: PreemptLowerPriority
description: "Customer-facing, revenue-impacting services"
```

| Field | What it does |
|---|---|
| `value` | Priority number. Higher wins. Values above 1 billion are reserved for system classes. |
| `globalDefault` | If `true`, Pods with no class get this priority. Only one class can be the default. |
| `preemptionPolicy` | `PreemptLowerPriority` lets a pending high-priority Pod evict lower-priority Pods to get scheduled. `Never` makes it queue ahead without evicting. |
| `description` | Documentation for humans. |

Use it in a Pod spec: `priorityClassName: business-critical`.

---

## 8. Level 6 – Security and governance

### 8.1 ServiceAccount + RBAC (least privilege)

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: checkout
  namespace: shop
  annotations:
    # EKS IRSA example. Use the equivalent annotation for GKE Workload Identity or Azure Workload Identity
    eks.amazonaws.com/role-arn: arn:aws:iam::123456789012:role/checkout
automountServiceAccountToken: false
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role                           # namespaced
metadata:
  name: configmap-reader
  namespace: shop
rules:
  - apiGroups: [""]                  # "" = core group
    resources: ["configmaps"]
    resourceNames: ["checkout-config"]   # narrow to specific objects
    verbs: ["get", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: checkout-configmap-reader
  namespace: shop
subjects:
  - kind: ServiceAccount
    name: checkout
    namespace: shop
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: configmap-reader
```

| Field | What it does |
|---|---|
| `ServiceAccount` | The Pod's identity. Without `serviceAccountName`, Pods use `default`, which you should not grant permissions to. |
| `annotations: eks.amazonaws.com/role-arn` | Cloud-specific link from this ServiceAccount to a cloud IAM role (IRSA on EKS). It lets Pods call cloud APIs without static keys. |
| `automountServiceAccountToken: false` | Do not mount a Kubernetes API token unless the app needs one. |
| `Role` | A namespaced set of permissions. Use `ClusterRole` for cluster-wide resources or to reuse a definition. |
| `rules[].apiGroups` | The API group of the resource. `""` is the core group (Pods, ConfigMaps, Secrets). Use `apps` for Deployments. |
| `rules[].resources` | The resource types the rule covers. |
| `rules[].resourceNames` | Restricts the rule to specific object names, for tighter access. |
| `rules[].verbs` | Allowed actions: `get`, `list`, `watch`, `create`, `update`, `patch`, `delete`. |
| `RoleBinding` | Grants a Role to subjects within one namespace. |
| `subjects[]` | Who receives the permissions: `User`, `Group` or `ServiceAccount` (with its `namespace`). |
| `roleRef` | Which Role to grant. It is **immutable**: to change it you delete and recreate the binding. |

Use `ClusterRole` and `ClusterRoleBinding` for cluster-wide resources. A common pattern is a `ClusterRole` bound with a `RoleBinding`, to reuse one definition per namespace.

Verify:

```bash
kubectl auth can-i get configmaps -n shop \
  --as=system:serviceaccount:shop:checkout
```

### 8.2 NetworkPolicy (default deny, then allow)

By default, all Pods can talk to all Pods. Lock this down. Requires a CNI that enforces policies (Calico, Cilium, and so on).

```yaml
# 1) Deny everything in the namespace
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: shop
spec:
  podSelector: {}                    # all Pods
  policyTypes: ["Ingress", "Egress"]
---
# 2) Allow ingress controller -> checkout
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-ingress-to-checkout
  namespace: shop
spec:
  podSelector:
    matchLabels:
      app.kubernetes.io/name: checkout
  policyTypes: ["Ingress"]
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: ingress-nginx
      ports:
        - port: 8080
---
# 3) Allow checkout -> db, and DNS
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-checkout-egress
  namespace: shop
spec:
  podSelector:
    matchLabels:
      app.kubernetes.io/name: checkout
  policyTypes: ["Egress"]
  egress:
    - to:
        - podSelector:
            matchLabels:
              app.kubernetes.io/name: db
      ports:
        - port: 5432
    - to:                            # DNS. Forgetting this is the #1 NetworkPolicy outage.
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
          podSelector:
            matchLabels:
              k8s-app: kube-dns
      ports:
        - port: 53
          protocol: UDP
        - port: 53
          protocol: TCP
```

| Field | What it does |
|---|---|
| `podSelector` | Which Pods the policy applies to. `{}` means every Pod in the namespace. |
| `policyTypes` | Which directions are controlled. Once a Pod is selected for a direction, everything not explicitly allowed in that direction is denied. |
| Policy 1 (`default-deny-all`) | Selects all Pods and lists no rules, so all ingress and egress is denied. Later policies add allowances (policies are additive). |
| `ingress[].from` | Allowed sources of incoming traffic. |
| `namespaceSelector` | Matches whole namespaces by label. `kubernetes.io/metadata.name` is set automatically on every namespace. |
| `podSelector` inside `from` / `to` | Matches Pods by label. |
| `ports[]` | Restricts the allowed destination ports and protocols. |
| `egress[].to` | Allowed destinations of outgoing traffic. |
| `namespaceSelector` + `podSelector` in one item | Both must match (AND). Two separate list items would mean either (OR). |
| Policy 3, DNS rule | Egress to `kube-dns` on port 53 (UDP and TCP). Without it, name lookups fail once egress is denied. |

Reading rule: inside one `from`/`to` list item, selectors are **AND**ed. Separate list items are **OR**ed. This is a frequent source of mistakes.

### 8.3 ResourceQuota and LimitRange

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: shop-quota
  namespace: shop
spec:
  hard:
    requests.cpu: "20"
    requests.memory: 40Gi
    limits.memory: 80Gi
    pods: "100"
    persistentvolumeclaims: "20"
    services.loadbalancers: "2"
---
apiVersion: v1
kind: LimitRange
metadata:
  name: shop-defaults
  namespace: shop
spec:
  limits:
    - type: Container
      defaultRequest:                # applied if the container sets none
        cpu: 100m
        memory: 128Mi
      default:                       # default limits
        memory: 256Mi
      max:
        memory: 4Gi
```

| Field | What it does |
|---|---|
| `ResourceQuota.spec.hard` | Hard caps on the total across the namespace. New objects that would exceed a cap are rejected. |
| `requests.cpu` / `requests.memory` | Sum of all Pod requests. |
| `limits.memory` | Sum of all Pod memory limits. |
| `pods`, `persistentvolumeclaims`, `services.loadbalancers` | Caps on the object counts. |
| `LimitRange.limits[].type: Container` | Applies per container. `Pod` and `PersistentVolumeClaim` types also exist. |
| `defaultRequest` | Request injected into containers that do not set one. |
| `default` | Limit injected into containers that do not set one. |
| `max` | The largest value a container may ask for. Larger requests are rejected. |

If a ResourceQuota covers CPU or memory, every Pod **must** specify requests and limits. A LimitRange supplies defaults so Pods are not rejected.

### 8.4 Pod Security Admission (namespace labels)

Built in, and it replaced PodSecurityPolicy.

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: shop
  labels:
    pod-security.kubernetes.io/enforce: restricted        # reject violating Pods
    pod-security.kubernetes.io/enforce-version: latest
    pod-security.kubernetes.io/warn: restricted           # also warn on apply
    pod-security.kubernetes.io/audit: restricted          # also log violations
```

| Label | What it does |
|---|---|
| `pod-security.kubernetes.io/enforce` | Pods that violate the level are **rejected**. |
| `pod-security.kubernetes.io/enforce-version` | Which Kubernetes version's definition of the level to use. `latest` follows the cluster. Pin a version for stability. |
| `pod-security.kubernetes.io/warn` | The client sees a warning on apply, but the Pod is still created. |
| `pod-security.kubernetes.io/audit` | The violation is recorded in the audit log only. |
| Rollout tip | Start with `warn` and `audit` only, fix the findings, then turn on `enforce`. |

Levels: `privileged` (no restrictions) → `baseline` → `restricted` (hardened).

### 8.5 External secrets (GitOps-safe)

Never commit raw Secrets. Commit a *reference* instead, using the External Secrets Operator:

```yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: checkout-secret
  namespace: shop
spec:
  refreshInterval: 1h
  secretStoreRef:
    kind: ClusterSecretStore
    name: aws-secrets-manager
  target:
    name: checkout-secret            # the K8s Secret that gets created
    creationPolicy: Owner
  data:
    - secretKey: DB_PASSWORD
      remoteRef:
        key: prod/shop/checkout
        property: db_password
```

| Field | What it does |
|---|---|
| `apiVersion: external-secrets.io/v1beta1` | A CRD installed by the External Secrets Operator. |
| `refreshInterval` | How often the operator re-reads the external store and updates the Kubernetes Secret. |
| `secretStoreRef` | The connection (store) to the external system. `ClusterSecretStore` is shared across namespaces. `SecretStore` is namespaced. |
| `target.name` | Name of the Kubernetes Secret the operator creates. Pods reference it as usual. |
| `target.creationPolicy: Owner` | The operator owns the Secret and deletes it with the ExternalSecret. |
| `data[].secretKey` | Key name in the resulting Kubernetes Secret. |
| `data[].remoteRef.key` / `property` | Path of the secret in the external store, and the field inside it. |

Alternatives: Sealed Secrets (encrypt in Git), SOPS + Kustomize/Helm, or the CSI Secrets Store driver.

---

## 9. Level 7 – Advanced patterns

### 9.1 Init containers

They run **sequentially, to completion, before** the app containers start.

```yaml
spec:
  initContainers:
    - name: wait-for-db
      image: busybox:1.36
      command: ["sh", "-c", "until nc -z db 5432; do echo waiting; sleep 2; done"]
    - name: fetch-assets
      image: curlimages/curl:8.8.0
      command: ["sh", "-c", "curl -fsSL https://assets.example.com/a.tgz | tar xz -C /assets"]
      volumeMounts:
        - name: assets
          mountPath: /assets
  containers:
    - name: app
      image: myorg/app:1.0.0
      volumeMounts:
        - name: assets
          mountPath: /assets
  volumes:
    - name: assets
      emptyDir: {}
```

| Field | What it does |
|---|---|
| `initContainers` | Containers that run **one at a time, in order, each to completion** before any app container starts. If one fails, the Pod restarts it (per `restartPolicy`) and the app never starts. |
| `wait-for-db` | A readiness gate: loops until `db:5432` accepts connections. |
| `fetch-assets` | Prepares data for the app by downloading and extracting into a shared volume. |
| `emptyDir: {}` | A scratch volume shared by all containers in the Pod. It is the hand-off point between init and app containers. |
| `volumeMounts` in both | Each container mounts the same volume name at the path it needs. |

### 9.2 Sidecars

Classic way: a second entry in `containers`. They share the network and can share volumes.

```yaml
containers:
  - name: app
    image: myorg/app:1.0.0
    volumeMounts:
      - { name: logs, mountPath: /var/log/app }
  - name: log-shipper
    image: fluent/fluent-bit:3.0
    volumeMounts:
      - { name: logs, mountPath: /var/log/app, readOnly: true }
volumes:
  - name: logs
    emptyDir: {}
```

| Field | What it does |
|---|---|
| Second entry in `containers` | A helper process in the same Pod. It shares the Pod's network (`localhost`) and any volumes it mounts. |
| `app` mounting `logs` | The app writes log files to the shared volume. |
| `log-shipper` with `readOnly: true` | The sidecar only reads those files and forwards them, and it cannot modify them. |
| `emptyDir` | The shared directory. It lives as long as the Pod. |

**Native sidecars** (K8s 1.29+ beta, enabled by default; GA in 1.33). An init container with `restartPolicy: Always` starts *before* the app, keeps running *alongside* it, and stops *after* it. This fixes the ordering and Job-never-completes problems of classic sidecars.

```yaml
spec:
  initContainers:
    - name: proxy
      image: envoyproxy/envoy:v1.30.0
      restartPolicy: Always          # <-- this makes it a native sidecar
  containers:
    - name: app
      image: myorg/app:1.0.0
```

| Field | What it does |
|---|---|
| `initContainers[].restartPolicy: Always` | Turns an init container into a **native sidecar**. It starts before the app, does not block startup after it is running, keeps running next to the app, and is stopped after the app exits. |
| Why it matters | Classic sidecars have no start-order guarantee and keep a Job from completing. Native sidecars fix both. |

### 9.3 Lifecycle hooks and graceful shutdown

```yaml
lifecycle:
  postStart:
    exec:
      command: ["sh", "-c", "echo started > /tmp/started"]
  preStop:
    httpGet:
      path: /drain
      port: 8080
```

| Field | What it does |
|---|---|
| `postStart` | Runs right after the container is created, in parallel with its main process. There is no ordering guarantee, and if it fails the container is killed. |
| `preStop` | Runs before `SIGTERM` is sent. The container's shutdown waits for it to finish. |
| `exec.command` | Runs a command inside the container. |
| `httpGet` | Calls an HTTP endpoint (here the app's `/drain`) so it can stop accepting new work. |

Shutdown sequence: Pod marked Terminating → endpoints removed (in parallel) → `preStop` runs → `SIGTERM` → wait up to `terminationGracePeriodSeconds` → `SIGKILL`. Set the grace period to at least `preStop` duration plus your drain time.

### 9.4 Projected volumes and short-lived tokens

Combine several sources into one directory. Also request a **bound, audience-scoped** service account token.

```yaml
volumes:
  - name: combined
    projected:
      sources:
        - configMap:
            name: checkout-config
        - secret:
            name: checkout-secret
        - serviceAccountToken:
            path: vault-token
            audience: vault
            expirationSeconds: 3600
        - downwardAPI:
            items:
              - path: labels
                fieldRef:
                  fieldPath: metadata.labels
```

| Field | What it does |
|---|---|
| `projected` | Merges several volume sources into **one** directory. |
| `sources[].configMap` / `secret` | Their keys appear as files. |
| `serviceAccountToken` | A short-lived, auto-rotated token written to `path`. It is bound to the Pod, so it is safer than the long-lived default token. |
| `audience` | The intended recipient (for example Vault). A service that checks the audience rejects tokens meant for others. |
| `expirationSeconds` | Lifetime of the token. The kubelet refreshes it before it expires. |
| `downwardAPI.items` | Writes Pod metadata (here: its labels) to a file. |

### 9.5 Immutable ConfigMaps and Secrets

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: checkout-config-v7           # version in the name; roll out by changing the reference
immutable: true                      # cannot be edited, which reduces API server load and accidents
data:
  LOG_LEVEL: info
```

| Field | What it does |
|---|---|
| `metadata.name: ...-v7` | Includes a version, because an immutable object cannot be edited. To change config, create `-v8` and point the Deployment at it. |
| `immutable: true` | The API rejects any change to `data`. It protects against accidental edits and lets the kubelet stop watching the object, which reduces API server load. The only way to change it is to delete and recreate it. |

### 9.6 Ephemeral storage and shared memory

```yaml
resources:
  requests:
    ephemeral-storage: 1Gi
  limits:
    ephemeral-storage: 2Gi
volumes:
  - name: dshm
    emptyDir:
      medium: Memory                 # tmpfs, counts against the memory limit
      sizeLimit: 512Mi
```

| Field | What it does |
|---|---|
| `requests.ephemeral-storage` / `limits.ephemeral-storage` | Reserves and caps local disk used for container logs, writable layers and `emptyDir`. A Pod that exceeds its limit is evicted. |
| `emptyDir.medium: Memory` | Backs the volume with RAM (tmpfs). It is fast, and its contents count against the container's memory limit. Typical use: `/dev/shm` for databases and ML frameworks. |
| `sizeLimit` | Caps the volume size. Exceeding it evicts the Pod. |

### 9.7 Custom Resource Definitions (CRDs) and operators

A CRD extends the API with your own kind. Most of the time you *use* CRDs from operators (cert-manager, Prometheus Operator, Argo CD, KEDA). Occasionally you define your own:

```yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: backups.ops.example.com      # must be <plural>.<group>
spec:
  group: ops.example.com
  scope: Namespaced
  names:
    plural: backups
    singular: backup
    kind: Backup
    shortNames: ["bk"]
  versions:
    - name: v1
      served: true
      storage: true
      subresources:
        status: {}
      schema:
        openAPIV3Schema:
          type: object
          properties:
            spec:
              type: object
              required: ["schedule"]
              properties:
                schedule:
                  type: string
                retentionDays:
                  type: integer
                  minimum: 1
                  default: 7
      additionalPrinterColumns:
        - name: Schedule
          type: string
          jsonPath: .spec.schedule
```

| Field | What it does |
|---|---|
| `metadata.name` | Must be `<plural>.<group>` exactly, or the API rejects it. |
| `spec.group` | The API group of the new kind (`ops.example.com`). It appears in `apiVersion` of instances. |
| `scope` | `Namespaced` or `Cluster`. |
| `names` | `plural` (used in URLs and `kubectl get backups`), `singular`, `kind` (the `kind:` in YAML), `shortNames` (aliases such as `bk`). |
| `versions[].name` | API version (`v1`). You can serve several during migrations. |
| `served` / `storage` | `served`: the version is available through the API. `storage`: this is the version saved in etcd. Exactly one version must be `storage: true`. |
| `subresources.status` | Adds a separate `/status` endpoint, so controllers update `status` without touching `spec`. |
| `schema.openAPIV3Schema` | Validation rules for the object. Without a schema, the API rejects the version. |
| `required`, `type`, `minimum`, `default` | Standard schema keywords: mandatory fields, data types, value limits, and defaults filled in by the API server. |
| `additionalPrinterColumns` | Columns shown by `kubectl get`. `jsonPath` points into the object. |

Then you create instances:

```yaml
apiVersion: ops.example.com/v1
kind: Backup
metadata:
  name: nightly
spec:
  schedule: "0 1 * * *"
```

The instance's `apiVersion` is `<group>/<version>` and its `kind` is the CRD's `names.kind`. Its `spec` must pass the schema above. A CRD only stores data. A controller (operator) must be running to act on these objects.

### 9.8 ValidatingAdmissionPolicy (policy as YAML, no webhook)

GA in 1.30. It uses CEL expressions to enforce rules at admission time.

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicy
metadata:
  name: require-resource-limits
spec:
  failurePolicy: Fail
  matchConstraints:
    resourceRules:
      - apiGroups: ["apps"]
        apiVersions: ["v1"]
        operations: ["CREATE", "UPDATE"]
        resources: ["deployments"]
  validations:
    - expression: >
        object.spec.template.spec.containers.all(c,
          has(c.resources) && has(c.resources.limits) && has(c.resources.limits.memory))
      message: "Every container must set a memory limit."
---
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicyBinding
metadata:
  name: require-resource-limits-shop
spec:
  policyName: require-resource-limits
  validationActions: ["Deny"]        # use ["Warn"] or ["Audit"] to trial first
  matchResources:
    namespaceSelector:
      matchLabels:
        kubernetes.io/metadata.name: shop
```

| Field | What it does |
|---|---|
| `ValidatingAdmissionPolicy` | The rule itself. It is evaluated inside the API server, with no webhook to deploy. |
| `failurePolicy: Fail` | If the policy cannot be evaluated, the request is rejected (the safe choice). `Ignore` lets it through. |
| `matchConstraints.resourceRules` | Which API requests the policy inspects: group, version, operations and resource type. |
| `validations[].expression` | A CEL expression that must evaluate to `true`. `object` is the incoming resource. Here, `all(...)` checks every container for a memory limit. |
| `validations[].message` | The error shown to the user when the rule fails. |
| `ValidatingAdmissionPolicyBinding` | Turns the policy on and decides where. A policy does nothing without a binding. |
| `policyName` | The policy to bind. |
| `validationActions` | `Deny` blocks, `Warn` warns the user, `Audit` records it. Use `Warn` or `Audit` first to see impact. |
| `matchResources.namespaceSelector` | Limits enforcement to chosen namespaces. |

For larger rule sets, use Kyverno or OPA Gatekeeper.

### 9.9 Gateway API (the successor to Ingress)

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: public
  namespace: infra
spec:
  gatewayClassName: nginx
  listeners:
    - name: https
      protocol: HTTPS
      port: 443
      hostname: "*.example.com"
      tls:
        mode: Terminate
        certificateRefs:
          - name: wildcard-tls
      allowedRoutes:
        namespaces:
          from: Selector
          selector:
            matchLabels:
              gateway-access: "true"
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: checkout
  namespace: shop
spec:
  parentRefs:
    - name: public
      namespace: infra
  hostnames: ["shop.example.com"]
  rules:
    - matches:
        - path: { type: PathPrefix, value: /api/checkout }
      backendRefs:
        - name: checkout-v1
          port: 80
          weight: 90                 # canary: 90/10 traffic split
        - name: checkout-v2
          port: 80
          weight: 10
```

| Field | What it does |
|---|---|
| `Gateway` | The entry point: a listening address and ports, owned by the platform team. |
| `gatewayClassName` | Which controller implementation provisions this gateway (similar to `ingressClassName`). |
| `listeners[]` | Each listener is a port plus protocol, with a unique `name`. |
| `listeners[].hostname` | Restricts the listener to matching hostnames (here a wildcard). |
| `tls.mode: Terminate` | The gateway decrypts TLS. `Passthrough` forwards encrypted traffic to the backend. |
| `certificateRefs` | The Secret holding the certificate and key. |
| `allowedRoutes.namespaces` | Which namespaces may attach routes to this listener. `Selector` allows only namespaces carrying the label (`gateway-access: "true"`). |
| `HTTPRoute` | Routing rules, owned by the app team and living in the app's namespace. |
| `parentRefs` | Which Gateway to attach to, by name and namespace. |
| `hostnames` | The hosts this route handles. |
| `rules[].matches` | Conditions: path, headers, query parameters, method. |
| `backendRefs[]` | Destination Services with `port` and an optional `weight`. |
| `weight` | Traffic share relative to the other backends. `90` and `10` is a 90/10 canary split. |

It separates roles (platform team owns `Gateway`, app teams own `HTTPRoute`) and supports traffic splitting, header matching and redirects natively.

### 9.10 Vertical Pod Autoscaler (right-sizing)

```yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: checkout
  namespace: shop
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: checkout
  updatePolicy:
    updateMode: "Off"                # recommendations only. Safe to run next to an HPA on other metrics.
```

| Field | What it does |
|---|---|
| `apiVersion: autoscaling.k8s.io/v1` | VPA is an add-on with its own CRD. Install it first. |
| `targetRef` | The workload to analyze. |
| `updatePolicy.updateMode` | `Off` only publishes recommendations (read them with `kubectl describe vpa`). `Initial` applies them only to new Pods. `Auto` / `Recreate` evicts Pods to apply new requests. |

Do not let VPA and HPA both act on CPU or memory for the same workload.

---

## 10. Managing many manifests

Plain YAML duplicates quickly across dev, staging and prod. Two standard tools solve this.

### 10.1 Kustomize (built into `kubectl`): patch, don't template

```
k8s/
├── base/
│   ├── kustomization.yaml
│   ├── deployment.yaml
│   ├── service.yaml
│   └── hpa.yaml
└── overlays/
    ├── dev/
    │   └── kustomization.yaml
    └── prod/
        ├── kustomization.yaml
        └── replica-patch.yaml
```

`base/kustomization.yaml`

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - deployment.yaml
  - service.yaml
  - hpa.yaml
labels:
  - pairs:
      app.kubernetes.io/part-of: shop
    includeSelectors: false          # do NOT touch immutable selectors
```

| Field | What it does |
|---|---|
| `apiVersion` / `kind: Kustomization` | Identifies the file to the `kustomize` engine. This is not a cluster object. |
| `resources` | The files, directories or other bases to include. A base is a plain, working set of manifests. |
| `labels[].pairs` | Adds these labels to every resource. |
| `includeSelectors: false` | Does not add the labels to selectors or Pod templates. Selectors are immutable, so changing them would break existing Deployments. |

`overlays/prod/kustomization.yaml`

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: shop-prod
resources:
  - ../../base
images:
  - name: registry.example.com/shop/checkout
    newTag: 1.4.2                    # CI bumps this one line
configMapGenerator:
  - name: checkout-config
    literals:
      - LOG_LEVEL=warn
patches:
  - path: replica-patch.yaml
  - target:
      kind: Deployment
      name: checkout
    patch: |-                        # inline JSON6902 patch
      - op: add
        path: /spec/template/spec/containers/0/resources/requests/cpu
        value: 500m
```

| Field | What it does |
|---|---|
| `namespace` | Sets the namespace on every resource, overriding what the base says. |
| `resources: [../../base]` | Starts from the base. An overlay contains only the **differences**. |
| `images[].name` / `newTag` | Rewrites the image tag everywhere that image appears, with no file editing. A CI job usually changes only this line (or runs `kustomize edit set image`). |
| `configMapGenerator` | Builds a ConfigMap from literals or files and appends a content hash to its name. References are rewritten automatically, so a config change triggers a rolling update. |
| `patches[].path` | A file containing a strategic merge patch. |
| `patches[].target` | Selects which resource an inline patch applies to (by kind, name, labels). |
| `patch: \|-` with `op` / `path` / `value` | A JSON6902 patch. `add`, `replace` and `remove` act on an exact JSON path. `/containers/0/` is the first container. |

`overlays/prod/replica-patch.yaml` (strategic merge patch):

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: checkout
spec:
  replicas: 6
```

A strategic merge patch is a partial manifest. The `apiVersion`, `kind` and `metadata.name` identify the target object. Only the fields you list are merged over the base, and everything else is kept. Lists of named items (such as `containers`) are merged by `name` rather than replaced.

```bash
kubectl kustomize overlays/prod         # render to inspect
kubectl diff -k overlays/prod           # see what would change
kubectl apply -k overlays/prod
```

### 10.2 Helm: templating plus packaging and versioning

```
checkout/
├── Chart.yaml
├── values.yaml
├── values-prod.yaml
└── templates/
    ├── _helpers.tpl
    ├── deployment.yaml
    ├── service.yaml
    └── hpa.yaml
```

`values.yaml`

```yaml
replicaCount: 3
image:
  repository: registry.example.com/shop/checkout
  tag: ""                            # defaults to Chart.appVersion
resources:
  requests: { cpu: 250m, memory: 256Mi }
  limits:   { memory: 512Mi }
autoscaling:
  enabled: true
  minReplicas: 3
  maxReplicas: 20
env: {}
```

| Value | What it does |
|---|---|
| `replicaCount` | Replica count, used only when autoscaling is off. |
| `image.repository` / `image.tag` | Referenced in the template as `.Values.image.repository`. An empty tag falls back to the chart's `appVersion`. |
| `resources` | A whole YAML block that the template copies in with `toYaml`. |
| `autoscaling.enabled` | A feature flag the templates use to switch the HPA on or off, and to decide whether to write `replicas`. |
| `env` | An empty map that the template loops over (`range`), so users can add variables without changing the chart. |

| Chart file | Purpose |
|---|---|
| `Chart.yaml` | Chart metadata: `name`, `version` (chart version), `appVersion` (the app's version). |
| `values.yaml` | Default values. |
| `values-prod.yaml` | Overrides for one environment, applied with `-f`. Later files and `--set` win. |
| `templates/` | Go templates rendered into manifests. |
| `templates/_helpers.tpl` | Named template snippets (names, labels). Files starting with `_` are not rendered as manifests. |

`templates/deployment.yaml` (key techniques):

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "checkout.fullname" . }}
  labels:
    {{- include "checkout.labels" . | nindent 4 }}
spec:
  {{- if not .Values.autoscaling.enabled }}
  replicas: {{ .Values.replicaCount }}      # omit when an HPA owns replicas
  {{- end }}
  selector:
    matchLabels:
      {{- include "checkout.selectorLabels" . | nindent 6 }}
  template:
    metadata:
      annotations:
        checksum/config: {{ include (print $.Template.BasePath "/configmap.yaml") . | sha256sum }}
      labels:
        {{- include "checkout.selectorLabels" . | nindent 8 }}
    spec:
      containers:
        - name: {{ .Chart.Name }}
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag | default .Chart.AppVersion }}"
          resources:
            {{- toYaml .Values.resources | nindent 12 }}
          {{- with .Values.env }}
          env:
            {{- range $k, $v := . }}
            - name: {{ $k }}
              value: {{ $v | quote }}
          {{- end }}
          {{- end }}
```

| Template construct | What it does |
|---|---|
| `{{ include "checkout.fullname" . }}` | Calls a named template from `_helpers.tpl` and inserts its output. `.` passes the current context. |
| `{{- include ... \| nindent 4 }}` | Inserts a block on a new line, indented by 4 spaces. `nindent` is essential for valid YAML. The leading `{{-` trims the whitespace before the tag. |
| `{{- if not .Values.autoscaling.enabled }} ... {{- end }}` | Conditional output. Here, `replicas` is written only when no HPA manages it. |
| `.Values.x` | A value from `values.yaml`, `-f` files or `--set`. |
| `.Chart.Name` / `.Chart.AppVersion` | Fields from `Chart.yaml`. |
| `\| default .Chart.AppVersion` | Fallback if the left side is empty. |
| `checksum/config: ... \| sha256sum` | Hashes the rendered ConfigMap into a Pod annotation. When the config changes, the hash changes, the Pod template changes and a rolling update starts. |
| `$.Template.BasePath` | Path of the templates directory. `$` is the root context, which stays reachable inside `range` and `with`. |
| `toYaml .Values.resources \| nindent 12` | Converts a values block back to YAML and indents it to the right depth. |
| `{{- with .Values.env }}` | Renders the block only if `env` is non-empty, and moves `.` to that value inside the block. |
| `{{- range $k, $v := . }}` | Loops over a map. `$k` is the key and `$v` the value. |
| `{{ $v \| quote }}` | Wraps the value in quotes, so it stays a string in the rendered YAML. |

`templates/_helpers.tpl`, which defines the named templates used above:

```
{{- define "checkout.fullname" -}}
{{- printf "%s-%s" .Release.Name .Chart.Name | trunc 63 | trimSuffix "-" }}
{{- end }}

{{- define "checkout.selectorLabels" -}}
app.kubernetes.io/name: {{ .Chart.Name }}
app.kubernetes.io/instance: {{ .Release.Name }}
{{- end }}

{{- define "checkout.labels" -}}
{{ include "checkout.selectorLabels" . }}
app.kubernetes.io/version: {{ .Chart.AppVersion | quote }}
app.kubernetes.io/managed-by: {{ .Release.Service }}
{{- end }}
```

| Part | What it does |
|---|---|
| `define "name" ... end` | Declares a reusable snippet you call with `include`. |
| `.Release.Name` | The name given to `helm install <name>`, which keeps multiple installs distinct. |
| `trunc 63 \| trimSuffix "-"` | Kubernetes names and label values are limited to 63 characters, so this truncates safely. |
| Separate `selectorLabels` | Selectors are immutable, so they contain only stable labels. The extra `labels` (such as version) go on metadata only. |

Key Helm techniques:

| Technique | Why |
|---|---|
| `toYaml ... \| nindent N` | Inject a values block with correct indentation |
| `{{- ... -}}` | Trim whitespace around actions |
| `\| quote` | Force a string (avoids the boolean/number problem) |
| `\| default x` | Fallback values |
| `include` + `_helpers.tpl` | Reuse label and name blocks |
| `checksum/config` annotation | Roll Pods when config changes |
| `required "msg" .Values.x` | Fail fast on missing values |

```bash
helm lint checkout/
helm template checkout ./checkout -f values-prod.yaml    # render locally
helm upgrade --install checkout ./checkout -n shop -f values-prod.yaml --atomic --timeout 5m
```

**Which one?** Kustomize suits your own apps with per-environment differences. Helm suits distributable packages and third-party software. Many teams combine them, for example by running `helm template` and then patching with Kustomize, or by using Argo CD with either.

---

## 11. Validate before you apply

Build this into every PR pipeline.

```bash
# 1. Client-side schema validation against the OpenAPI schema
kubeconform -strict -summary -ignore-missing-schemas k8s/

# 2. Server-side validation (talks to the API server, runs admission, and does not persist)
kubectl apply -f deployment.yaml --dry-run=server

# 3. Preview the actual change against the live cluster
kubectl diff -f deployment.yaml

# 4. Best-practice linting
kube-linter lint k8s/
kubescape scan k8s/                  # security posture and NSA/CIS frameworks
trivy config k8s/                    # misconfiguration scan

# 5. Helm
helm lint ./chart && helm template ./chart | kubeconform -strict -

# 6. Policy tests
conftest test k8s/ -p policy/        # OPA/Rego
```

Use **server-side apply** for controllers and GitOps tools. It tracks field ownership and avoids conflicts:

```bash
kubectl apply --server-side --field-manager=ci-pipeline -f manifest.yaml
```

Handy editor setup: install the **Red Hat YAML** and **Kubernetes** extensions in VS Code. They give schema validation and autocomplete as you type.

---

## 12. Production checklist

**Workload**

- [ ] Image pinned to an immutable tag or digest (no `:latest`)
- [ ] `replicas >= 2` (3 for critical services) and spread across zones
- [ ] CPU and memory `requests` set, memory `limits` set
- [ ] `readinessProbe` set, `startupProbe` for slow starters, and liveness checks **no external dependencies**
- [ ] `RollingUpdate` with `maxUnavailable: 0`, plus `preStop` and a matching grace period
- [ ] App handles `SIGTERM`
- [ ] `PodDisruptionBudget` defined
- [ ] `HPA` configured (and `replicas` omitted from the Deployment)
- [ ] `topologySpreadConstraints` or anti-affinity
- [ ] `priorityClassName` for critical services

**Security**

- [ ] `runAsNonRoot`, `readOnlyRootFilesystem`, `allowPrivilegeEscalation: false`, `drop: [ALL]`, `seccompProfile: RuntimeDefault`
- [ ] Dedicated `ServiceAccount` per app, token automount off unless needed
- [ ] Least-privilege RBAC (no wildcards, no `cluster-admin`)
- [ ] `NetworkPolicy` default-deny plus explicit allows (including DNS)
- [ ] Secrets from an external manager, not committed
- [ ] Pod Security `restricted` on the namespace
- [ ] Image scanning and signature verification in CI

**Operations**

- [ ] Standard labels (`app.kubernetes.io/*`) and owner/runbook annotations
- [ ] `ResourceQuota` and `LimitRange` per namespace
- [ ] Manifests validated in CI (`kubeconform`, `kube-linter`, `--dry-run=server`)
- [ ] Config in Kustomize/Helm, with environments differing only by overlays or values
- [ ] Deployed through GitOps (Argo CD or Flux). Nobody runs `kubectl edit` on prod.
- [ ] Metrics, logs and alerts wired up (ServiceMonitor, PrometheusRule)

---

## 13. Troubleshooting cheatsheet

| Symptom | Likely cause | Command |
|---|---|---|
| `Pending` | Insufficient resources, unbound PVC, taint or affinity mismatch | `kubectl describe pod <p>` and read **Events** |
| `ImagePullBackOff` | Wrong image or tag, missing `imagePullSecrets` | `kubectl describe pod <p>` |
| `CrashLoopBackOff` | App crashes, bad config, failing liveness probe | `kubectl logs <p> --previous` |
| `OOMKilled` (exit 137) | Memory limit too low | `kubectl describe pod <p>` shows Last State |
| Service has no traffic | Selector does not match, readiness failing, wrong `targetPort` | `kubectl get endpoints <svc>` |
| Ingress 404/502 | Wrong backend service or port, no ready endpoints | `kubectl describe ingress <i>` |
| `error validating data` | Wrong field name or indentation | `kubectl explain <path>` |
| Rollout stuck | Readiness probe failing, quota exceeded, image error | `kubectl rollout status deploy/<d>` |
| `Forbidden` | RBAC | `kubectl auth can-i <verb> <res> --as=...` |
| HPA shows `<unknown>` | No metrics-server, or no `requests` on the Pod | `kubectl describe hpa <h>` |

Debug toolkit:

```bash
kubectl get events -n shop --sort-by=.lastTimestamp
kubectl get pod <p> -o yaml                       # see the actual applied state
kubectl debug -it <pod> --image=busybox:1.36 --target=<container>   # ephemeral debug container
kubectl run tmp --rm -it --image=nicolaka/netshoot -- bash          # network debugging
kubectl port-forward svc/web 8080:80 -n shop
kubectl get all,ingress,pvc,cm,secret -n shop
```

---

## Suggested learning path

1. **Week 1:** Namespace → Pod → Deployment → Service → ConfigMap/Secret. Use `kubectl explain` and `--dry-run` constantly.
2. **Week 2:** Probes, resources, rolling updates, Ingress, PVC. Deliberately break each one and read the events.
3. **Week 3:** StatefulSet, Jobs, HPA, PDB, scheduling constraints, RBAC, NetworkPolicy.
4. **Week 4:** Kustomize and Helm, CI validation, GitOps, policy-as-code, CRDs and operators.

Practice locally with **kind** or **minikube**, and run every manifest through `kubeconform` and `kubectl apply --dry-run=server` before you trust it.
