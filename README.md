# Let an AI agent in a Teleport Beam fix Kubernetes, with a person approving every change

[HolmesGPT](https://github.com/HolmesGPT/holmesgpt), an open source SRE
agent, runs in a [Teleport Beam](https://www.beams.run/docs/), a short-lived
sandbox VM with its own Teleport identity. It can read every Kubernetes
cluster you connect and change nothing until a person approves one specific
request. Teleport decides which tools it may call, records every call with
its arguments, and the calls reach Kubernetes as the Beam's own identity, not
a shared service account.

Everything is standard parts: Teleport roles, [Access Requests](https://www.beams.run/docs/identity/access-requests/)
and MCP access, the upstream [kubernetes-mcp-server](https://github.com/containers/kubernetes-mcp-server),
Kubernetes RBAC, and HolmesGPT configuration. There is no custom code.

**Don't have Beams yet?** [Try it free](https://www.beams.run/signup.html).

**Want it to run unattended?** [teleport-sre-agents-k8s](https://github.com/jsabo/teleport-sre-agents-k8s)
runs the same agent in Kubernetes on a schedule, as a Teleport bot: it finds
problems and files the requests by itself, and a person only approves.

**Want it triggered by a real alert instead of a schedule or a person?**
[teleport-agents-on-call](https://github.com/jsabo/teleport-agents-on-call)
creates one fresh Beam per alert: a standing bot spawns it, hands it just
enough access to investigate that one incident, and the Beam is gone once
the fix is approved and applied.

## What you'll see

1. You break a workload with `kubectl apply`, through Teleport: a container
   killed for using too much memory, a volume that fills up, a typo in a
   ConfigMap name.
2. The agent, in a Beam, reads the cluster through Teleport and works out the
   root cause.
3. It files a Teleport Access Request that names the exact change: the
   field, the old value and the new value.
4. You approve it in the Teleport Web UI. You can approve your own agent's
   request: the requester is the Beam's identity, not you.
5. The agent makes that one change, and the workload is healthy again.
6. The audit log shows every tool call with its arguments, and who approved
   what.

```mermaid
flowchart LR
  you([You]) -- approve --> tp
  subgraph beam [Teleport Beam]
    holmes[HolmesGPT]
  end
  holmes -- tsh mcp connect --> tp[Teleport<br/>allowed tools, requests, audit]
  tp -- tunnel opened from the cluster --> app
  subgraph k8s [Kubernetes cluster]
    app[Teleport Application Service] --> mcp[kubernetes-mcp-server]
    mcp -- the caller's Teleport token --> api[Kubernetes API and RBAC]
  end
```

## Quickstart: a demo cluster on your machine

The quickstart creates a local Kubernetes cluster named `demo` with
[kind](https://kind.sigs.k8s.io/) and connects it to your Beams tenant. Both
connections start from the cluster and go out to Teleport over HTTPS, so it
works from a laptop behind NAT. To use a cluster you already have, see
[Use your own cluster](#use-your-own-cluster).

You need:

- A Beams tenant (Teleport 19). `tsh` and `tctl` signed in
  (`tsh login --proxy=<your tenant>`) as a user who can create roles, apps,
  join tokens and phases.
- Docker, [kind](https://kind.sigs.k8s.io/docs/user/quick-start/#installation),
  `kubectl`, Helm and `jq`.

### 1. Get the repository and set two variables

```bash
git clone https://github.com/jsabo/teleport-sre-agents-beams.git
cd teleport-sre-agents-beams
PROXY=<your tenant>      # for example example.beams.run
CLUSTER=demo
```

Run every command below from this directory, in this shell.

### 2. Create the roles

```bash
tctl create -f teleport/roles.yaml
tctl create -f demo/roles.yaml
```

| Role | Give it to |
|---|---|
| `sre-agent` | everyone who starts agent Beams: you can give a Beam only roles you hold |
| `sre-agent-approver` | the people who approve changes |
| `sre-agent-write` | nobody: only an approved request grants it |
| `sre-demo-operator` | the people who run the demo: break and watch the demo workloads through Teleport |

Add `sre-agent`, `sre-agent-approver` and `sre-demo-operator` to yourself. For a local user
(password or passkey), this keeps your other roles:

```bash
me=$(tsh status --format=json | jq -r .active.username)
roles=$(tctl get "users/$me" --format=json | jq -r '.[0].spec.roles | join(",")')
tctl users update "$me" --set-roles="$roles,sre-agent,sre-agent-approver,sre-demo-operator"
```

With SSO, map the roles in your identity provider instead. Then sign out and
in again, so your certificate carries the new roles:

```bash
tsh logout --proxy=$PROXY && tsh login --proxy=$PROXY
```

### 3. Create the demo cluster

```bash
sed "s/TELEPORT_PROXY/$PROXY/" demo/kind.yaml | kind create cluster --config=-
```

Its API server already trusts Teleport's tokens for the app `sre-mcp-demo`.
The install steps use kind's admin context, `kind-demo`; you run the demo
itself through Teleport.

### 4. Connect the cluster to Teleport

Create the namespaces the agent may fix and install the MCP server:

```bash
kubectl --context kind-demo apply -f demo/namespaces.yaml
helm upgrade --install sre-mcp cluster/sre-mcp --kube-context kind-demo \
  --namespace sre-mcp --create-namespace \
  --set cluster=$CLUSTER --set teleportProxy=$PROXY \
  -f demo/values.yaml
```

Run a Teleport agent in the cluster. Its Application Service serves the
agent's MCP app; its Kubernetes Service lets people reach the cluster through
Teleport. It joins with a token that expires after 15 minutes and opens a
tunnel out to Teleport:

```bash
helm repo add teleport https://charts.releases.teleport.dev && helm repo update
token=$(tctl tokens add --type=kube,app --ttl=15m --format=text)
helm install teleport-sre-agent teleport/teleport-kube-agent --version 19.0.1 \
  --kube-context kind-demo --namespace teleport-sre-agent --create-namespace \
  --set 'roles=kube\,app' --set proxyAddr=$PROXY:443 --set authToken="$token" \
  --set kubeClusterName=$CLUSTER --set labels.sre-demo=enabled \
  --set "appResources[0].labels.mcp-cluster=$CLUSTER"
```

Register the app and check both:

```bash
sed "s/KUBE_CLUSTER/$CLUSTER/g" cluster/mcp-app.yaml | tctl create
tsh mcp ls
tsh kube ls
```

`sre-mcp-demo` is listed as an MCP server; its Allowed Tools column shows your
own roles' tools, not the agent's. `demo` is listed as a Kubernetes cluster.

### 5. Build the Beam image

```bash
tsh phase apply -f beams/sre-agent.yaml
```

This builds a [Beams phase](https://www.beams.run/docs/phases/getting-started/),
an image in two layers: `sre-agent-tools`
installs HolmesGPT on the default Beams image, and `sre-agent` adds
`agent/`. It takes about 2½ minutes. `agent/clusters.yaml` already lists the
`demo` cluster.

## Demo scenarios

Each demo namespace holds one common failure. Any of them works for the demo:

| Namespace | What you see | Root cause | The fix the agent requests |
|---|---|---|---|
| `demo-oomkill` | CrashLoopBackOff, OOMKilled | the container needs 200 MiB, its limit is 128Mi | raise the memory limit |
| `demo-image-pull` | ImagePullBackOff | the image tag does not exist | set a valid tag |
| `demo-disk-full` | CrashLoopBackOff, "No space left on device" in the log | writes a 64 MiB index to a cache volume capped at 16Mi | raise the volume's `sizeLimit` |
| `demo-bad-config` | CreateContainerConfigError | refers to ConfigMap `app-confg`; the real one is `app-config` | correct the reference |
| `demo-readiness` | Running but 0/1 Ready; the Service has no endpoints | the readiness probe checks port 8080, nginx listens on 80 | point the probe at port 80 |
| `demo-pending` | Pending, FailedScheduling: Insufficient cpu | requests 64 CPUs | lower the CPU request |

Each one takes the agent about a minute to investigate and about 30 seconds
to fix. Measured with `claude-sonnet-5` on the quickstart cluster, each
scenario broken and fixed three times (18 runs): every investigation filed one
request without asking, every fix made only the change in the request, and
every workload ended healthy. The same scenarios on k3s and Talos clusters
gave the same fixes.

| Namespace | Investigate | Apply | The change it made |
|---|---|---|---|
| `demo-oomkill` | 46–51 s, 10 tool calls | 30–32 s, 5 tool calls | memory limit 128Mi → 256Mi |
| `demo-image-pull` | 35–43 s, 6–8 tool calls | 26–30 s, 4–5 tool calls | image `nginx:1.27-alpine-broken` → `nginx:1.27-alpine` |
| `demo-disk-full` | 42–59 s, 7–11 tool calls | 31–33 s, 5 tool calls | `sizeLimit` 16Mi → 128Mi |
| `demo-bad-config` | 38–45 s, 7–9 tool calls | 27–30 s, 4–5 tool calls | `app-confg` → `app-config` |
| `demo-readiness` | 41–43 s, 7–9 tool calls | 31–33 s, 5 tool calls | probe port 8080 → 80 |
| `demo-pending` | 50–51 s, 9–11 tool calls | 26–29 s, 4 tool calls | CPU request `64` → `64m` |

## Run the demo

Keep three windows open:

| Window | What it shows |
|---|---|
| A terminal on your machine | the broken pods, then the fix landing |
| A shell in the Beam | HolmesGPT at work |
| The Teleport Web UI | the request to approve, then the Audit Log |

1. **Break the workloads.** On your machine, sign in to the demo cluster
   through Teleport, break all six, and watch one. Your `kubectl` commands go
   through Teleport as you, and each one is in the audit log:

   ```bash
   tsh kube login demo
   kubectl apply -f demo/scenarios/
   kubectl -n demo-disk-full get pods -w
   ```

   Watch one namespace at a time: `sre-demo-operator` reaches only the
   `demo-*` namespaces, so `kubectl get pods -A` is refused.

2. **Start a Beam.** On your machine, in a second terminal:

   ```bash
   tsh beams add --phase=sre-agent --roles=sre-agent --no-share-connected-accounts
   ```

   This creates a Beam from the phase and opens a shell in it. The Beam
   [delegates](https://www.beams.run/docs/identity/delegation/) only
   `sre-agent` from your own roles, none of the rest, and none of your
   connected accounts such as GitHub. If you close the shell, `tsh beams ls`
   lists your Beams and `tsh beams ssh <beam>` opens a new one.

3. **Investigate.** In the Beam. To use another scenario, replace
   `demo-disk-full` with a namespace from the table above:

   ```bash
   holmes ask -n --refresh-toolsets "Find what is broken in namespace demo-disk-full on cluster demo and file an access request for the fix."
   ```

   HolmesGPT reads the cluster, works out the root cause, files one access
   request listing the exact changes, and stops. The wording varies from run
   to run, but it always ends with the request ID, when the request expires,
   the reason, and the two lines for step 5:

   ```text
   Fix filed as Teleport access request:

    • Request ID: <request ID>
    • Access Expires: Fri, 04 Dec 2026 13:54:36 UTC
    • Reason: increase spec.template.spec.volumes[name=cache].emptyDir.sizeLimit on
      Deployment demo-disk-full/search from 16Mi to 128Mi

   Once approved, run:

    tsh request show <request ID> > request.txt
    tsh login --request-id=<request ID>
   ```

4. **Approve.** In the Web UI, open Access Requests, read the reason, and
   approve it. Or, on your machine:

   ```bash
   tsh request review --approve --reason="<why>" <request ID>
   ```

   The request expires after the time set in `sre-agent`'s
   `request.max_duration` (`teleport/roles.yaml`), 30 minutes by default,
   approved or not. Nothing retries: if it expires, run step 3 again for a
   new request.

5. **Use the approved request.** In the Beam, run the two lines the agent
   printed. The first saves the request to `request.txt`, because while the
   Beam uses a request, Teleport does not let it read requests:

   ```bash
   tsh request show <request ID> > request.txt
   tsh login --request-id=<request ID>
   ```

6. **Apply.** In the Beam. HolmesGPT makes exactly the calls the reason
   lists, then checks that the workload is healthy. Your terminal shows the
   new pod start and turn Ready:

   ```bash
   holmes ask -n --refresh-toolsets --file request.txt "This access request was approved. Apply it."
   ```

7. **Return to read-only.** In the Beam. `tsh login` gives the Beam a fresh
   certificate; without it, `tsh` stops working when the request expires:

   ```bash
   tsh request drop
   tsh login
   ```

Repeat from step 3 with another namespace.

**Reset for the next demo.** On your machine, apply the scenarios again, all
of them or one file, as often as you like. Applying a file restores the
broken spec, and because the Deployments use the `Recreate` strategy, the
fixed pod is replaced rather than kept running beside the broken one:

```bash
kubectl apply -f demo/scenarios/
```

When you are done, `exit` the Beam and remove it with `tsh beams rm <beam>`.

## Where to see what the agent did

| What | Where |
|---|---|
| Every tool call, its arguments, and whether it was allowed | Web UI: Audit Log, MCP events |
| Each request, its reason, and who reviewed it | Web UI: Access Requests, and the Audit Log |
| A summary of the session, with anything risky flagged | Web UI: Audit, Session Recordings ([Agentic Session Summaries](https://www.beams.run/docs/security/agentic-session-summaries/)) |
| Your own `kubectl` commands, such as breaking a workload | Web UI: Audit Log, Kubernetes request events |
| Each Kubernetes API call the agent makes | the cluster's API audit log, if enabled, as `teleport-oidc:bot-beam-<id>` |

## Use your own cluster

The steps are the same as the quickstart, with four differences. You need
admin `kubectl` access and the ability to configure the cluster's API
server.

1. **Name it.** Set `CLUSTER=<name>`, for example its name in `tsh kube ls`,
   and point `kubectl` at it.
2. **Make its API server trust Teleport** instead of quickstart step 3.
   Follow [docs/kubernetes-trust.md](docs/kubernetes-trust.md) for
   self-managed clusters, EKS, AKS or GKE. You need your proxy address and
   the app URI,
   `mcp+http://sre-mcp-<name>.sre-mcp.svc.cluster.local:8080/mcp`. This is a
   one-time setting.
3. **Choose the namespaces the agent may fix.** In quickstart step 4, create
   your namespaces and replace `-f demo/values.yaml` with
   `--set 'remediateNamespaces={payments,checkout}'`. The install fails if a
   listed namespace does not exist. Skip `demo/namespaces.yaml` unless you
   want the scenarios there too.
4. **Serve only the app.** In quickstart step 4, use your cluster's context
   instead of `kind-demo`, create the token with `--type=app`, and install
   the agent with `--set roles=app`, without `kubeClusterName` and `labels`.
   Your cluster is usually already in Teleport Kubernetes Access, and a
   second Kubernetes Service under the same name would conflict with it.

Then add the cluster to `agent/clusters.yaml`: uncomment the example and put
the cluster's name in all three places. Re-run
`tsh phase apply -f beams/sre-agent.yaml`; Beams started afterwards can reach
it.

## Make it real

- **Approve from Slack or Teams:** Teleport shows pending requests in the Web
  UI; for Slack, Microsoft Teams, PagerDuty and others, add an
  [access request plugin](https://goteleport.com/docs/identity-governance/access-request-plugins/).
- **Change which namespaces the agent may fix:** create the namespaces, then
  re-run the `helm upgrade` with the new list.
- **Stop an agent now:** `tctl lock --user=bot-beam-<id>` blocks the Beam's
  identity everywhere, mid-session. `tsh beams rm <beam>` deletes it.
- **Model and cost:** `agent/model_list.yaml` sets the model,
  `claude-sonnet-5` through the Beams LLM Gateway. See
  [LLM budgets](https://www.beams.run/docs/llm/budgets/) for usage limits.
- **Upgrade:** the versions are pinned in three places: the
  kubernetes-mcp-server image in `cluster/sre-mcp/values.yaml`, HolmesGPT in
  `beams/sre-agent.yaml`, and the Application Service chart in quickstart
  step 4. Change one, re-run its step.

## How it works

1. **One path to each cluster.** The Helm chart `cluster/sre-mcp` runs
   kubernetes-mcp-server in the cluster, and Teleport serves it as the MCP
   app `sre-mcp-<cluster>`. (MCP, the Model Context Protocol, is how agents
   call tools.) HolmesGPT's own Kubernetes and shell tools are off; its only
   route to a cluster is `tsh mcp connect sre-mcp-<cluster>`.
2. **Reads are standing.** The role `sre-agent` allows ten read tools: pods,
   events, logs and resources. Teleport hides every other tool.
3. **Writes need an approved request.** The agent files a Teleport Access
   Request for the role `sre-agent-write` on one cluster's app, with every
   change in the reason. A person approves or denies it. An approval lasts at
   most 30 minutes (`sre-agent`'s `request.max_duration` in
   `teleport/roles.yaml`).
4. **Every call runs as the caller.** Teleport adds a token for the caller to
   each request (`Authorization: Bearer {{internal.id_token}}`, valid for at
   most 10 minutes). kubernetes-mcp-server passes it on to the Kubernetes
   API, which trusts Teleport as an OIDC issuer and sees the user
   `teleport-oidc:bot-beam-<id>` in the groups `teleport-oidc:<role>`.
5. **Kubernetes enforces the same limits.** The group
   `teleport-oidc:sre-agent` is bound to the built-in `view` ClusterRole,
   which cannot read Secrets. The group `teleport-oidc:sre-agent-write` may
   update and scale workloads and delete pods, only in the namespaces you
   list, and the token carries it only while a request is approved. The
   server's own ServiceAccount has no permissions, and a call without a token
   gets 401.

| Who | Can read | Can change |
|---|---|---|
| A Beam holding `sre-agent` | workloads, events and logs in every connected cluster, not Secrets | nothing |
| The same Beam with an approved `sre-agent-write` | the same | workloads in the listed namespaces of one cluster, for up to 30 minutes |
| Anything that reaches the MCP server without Teleport | nothing | nothing |

The [Beams Kubernetes guide](https://www.beams.run/docs/mcp/k8s-clusters/)
runs kubernetes-mcp-server inside the Beam instead. There, Teleport sees the
Kubernetes API calls but not the tool calls. Serving it from the cluster as
an MCP app is what lets Teleport filter and record each tool call.

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `invalid access request "<id>"` from `tsh login --request-id` | the request expired, 30 minutes after it was created by default. Start again from step 3 of Run the demo. |
| A session gets flagged as "passed an AWS secret access key" or similar, but didn't | Beams classifiers are LLM judges, not regexes; a long hex or UUID string quoted in the agent's own narration can be misread as key material. Check the flagged text in the session summary before treating it as a real exposure. |
| `ERROR: Active profile expired.` in the Beam | a dropped or expired request left `tsh` on its certificate. Run `tsh login`. |
| HolmesGPT says the write tools are missing | the request is not approved, or step 5 of Run the demo was skipped. Check with the reviewer, then run step 5. |
| `'dict' object has no attribute 'builtin_allowlist'` | a HolmesGPT 0.49.0 bug; add `--refresh-toolsets` to `holmes ask`. |
| A tool call fails with 401 | the API server does not accept the token: check the API server trust, and that the Application Service is v19. |
| A tool call fails with 403 naming `teleport-oidc:bot-beam-<id>` | Kubernetes RBAC refused it: a namespace not in `remediateNamespaces`, or a Secret. |
| `sre-mcp-<cluster>` missing from `tsh mcp ls`, or `demo` missing from `tsh kube ls` | no Teleport agent serves it: check the `teleport-sre-agent` pod and its `mcp-cluster` label. With kind, the machine running it must be awake. |
| Your own `kubectl` returns Forbidden | `sre-demo-operator` reaches only the `demo-*` namespaces, one at a time; `-A` and other namespaces are refused. For admin work on the quickstart cluster, add `--context kind-demo`. |

## Uninstall

1. Remove the agent Beams and the image:

   ```bash
   tsh beams ls
   tsh beams rm <beam>
   tsh phase rm sre-agent
   tsh phase rm sre-agent-tools
   ```

2. Remove each cluster's app and what you installed in the cluster.
   For the quickstart cluster, stop the Application Service first so it
   leaves Teleport at once; deleting the cluster removes everything else:

   ```bash
   helm uninstall teleport-sre-agent -n teleport-sre-agent --kube-context kind-demo
   tctl rm app/sre-mcp-demo
   kind delete cluster --name demo
   ```

   For your own cluster:

   ```bash
   tctl rm app/sre-mcp-<cluster>
   helm uninstall teleport-sre-agent -n teleport-sre-agent
   helm uninstall sre-mcp -n sre-mcp
   kubectl delete namespace sre-mcp teleport-sre-agent
   kubectl delete -f demo/scenarios/ -f demo/namespaces.yaml   # if you installed the scenarios
   ```

   Then undo the API server setting from
   [docs/kubernetes-trust.md](docs/kubernetes-trust.md).

3. Take the roles off every user that holds them, sign out and in again,
   then delete the roles. A role that is still on your own certificate
   cannot be deleted cleanly.

   ```bash
   tctl rm role/sre-agent-write
   tctl rm role/sre-agent-approver
   tctl rm role/sre-agent
   tctl rm role/sre-demo-operator
   ```

## Limits

- An approval grants the three write tools on one cluster's app for up to
  30 minutes (`sre-agent`'s `request.max_duration` in `teleport/roles.yaml`),
  not one specific call. The skill tells HolmesGPT to make only the calls in
  the reason, and the audit log shows exactly which calls it made.
- A Beam is [never reused](https://www.beams.run/docs/runtime/limits/) and
  expires on its own after about 11 hours regardless of what you do with it;
  `tsh beams rm` just removes it from `tsh beams ls` sooner.
- The write group may update and scale Deployments, StatefulSets and
  DaemonSets and delete Pods. It cannot read Secrets, change ConfigMaps or
  RBAC, or create anything. Edit `cluster/sre-mcp/templates/rbac.yaml` to
  allow more.
- HolmesGPT's shell can run only `tsh request search` and
  `tsh request create`. What it can request is limited by Teleport, not by
  the shell: `sre-agent` can request only `sre-agent-write`.

## Tested with

Teleport 19 (Beams) with `tsh` 18.11.10, HolmesGPT 0.49.0,
kubernetes-mcp-server v0.1.3, the `teleport-kube-agent` chart 19.0.1,
`claude-sonnet-5`, Helm 4.3.1, and kind v0.33.0 (Kubernetes v1.37.0), k3s and
Talos clusters.

## Layout

| Path | Contents |
|---|---|
| `teleport/roles.yaml` | Roles `sre-agent`, `sre-agent-write`, `sre-agent-approver` |
| `cluster/sre-mcp/` | Helm chart: kubernetes-mcp-server and the Kubernetes RBAC for both groups |
| `cluster/mcp-app.yaml` | The Teleport MCP app for one cluster, with the token header |
| `cluster/apiserver/authentication-config.yaml` | API server configuration for self-managed clusters |
| `docs/kubernetes-trust.md` | Trusting Teleport's tokens on self-managed clusters, EKS, AKS and GKE |
| `beams/sre-agent.yaml` | The Beams phase: HolmesGPT and `agent/` |
| `agent/clusters.yaml` | The clusters the agent can reach: one MCP server each |
| `agent/config.yaml` | HolmesGPT: the model, the skill, the shell allow-list, toolsets off |
| `agent/model_list.yaml` | The model, through the Beams LLM Gateway |
| `agent/skills/teleport-change-request/SKILL.md` | How the agent requests a change and applies an approved one |
| `agent/holmesgpt.sh` | Raises HolmesGPT's per-command memory cap so `tsh` can run |
| `demo/kind.yaml` | The quickstart cluster, with its API server trusting Teleport |
| `demo/namespaces.yaml` | The six demo namespaces, each opened to the demo presenter's role |
| `demo/roles.yaml` | Role `sre-demo-operator`: break and watch the demo workloads through Teleport |
| `demo/scenarios/` | The six broken workloads, one file each |
| `demo/values.yaml` | Chart values that open the demo namespaces to approved changes |
