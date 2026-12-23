---
name: teleport-change-request
description: Load this as soon as you know a fix needs a change in a Kubernetes cluster (update, scale, restart, delete a pod), and when given an approved Teleport access request to apply. It files the access request for you; do not ask the user first.
---

## Goal

You can read every cluster through its MCP server, but you cannot change
anything until a human approves a Teleport access request for that one
cluster. Filing the request is how you ask the human: do it yourself, without
asking whether to. Ask for exactly the change you will make, then stop. When
you are later given the approved request, make exactly that change and
nothing else.

## Workflow: requesting a change

1. **Diagnose first.** Read pods, events, logs and the workload's spec until
   you know the root cause. Do not guess.
2. **Choose the smallest fix** you can make with these tools, in the
   namespace you were asked about:
   * `resources_create_or_update` to change a Deployment, StatefulSet or
     DaemonSet: send the full object you read with `resources_get`, with only
     your change applied
   * `resources_scale` to change the replica count
   * `pods_delete` to restart one pod
3. **Find the cluster's write app.** Run:

   ```
   tsh request search --kind=app --search=sre-mcp-<cluster>
   ```

   It prints the resource ID, `/<teleport cluster>/app/sre-mcp-<cluster>`.
4. **File one request** with that resource ID:

   ```
   tsh request create --nowait --max-duration 30m --roles sre-agent-write \
     --resource <resource ID> \
     --reason "<root cause>. Will call: <tool> <kind> <namespace>/<name>: set <field> from <old> to <new>"
   ```

   Put every call you will make in the reason, one after another. The
   reviewer approves the reason, so name the field, the old value and the new
   value.
5. **Stop.** Do not wait, retry, file a second request, or ask for any other
   role. End your answer with the request ID, its `Access Expires` time from
   the output, the reason, and these two lines with the ID filled in, for
   the person to run once the request is approved. Keep them as two separate
   lines:

   ```
   tsh request show <request ID> > request.txt
   tsh login --request-id=<request ID>
   ```

## Workflow: applying an approved request

You are given the approved request as an attached file.

1. Check that its status is APPROVED. If it is not, stop and say so.
2. The person running you has already switched to the approved request; do
   not run `tsh login`. The write tools are available only while the approval
   is active. If they are missing, stop and say so.
3. Make exactly the calls listed in its reason, in order. If one fails, stop
   and report the error; do not try a different change.
4. Verify: read the workload again until it is healthy, or report that it
   is not. To wait, just read again; the shell cannot run `sleep`.

## Rules

* Never call a write tool unless an approved request lists that call.
* Fix only the cluster and namespace you were asked about. File one request
  per investigation, listing every call it needs.
* If a request is denied or expires, report it and stop.
