---
name: infra
description: "Use for bash, cron/log jobs, Terraform, Kubernetes/kubectl, Docker images and secrets. Open this file before acting. Rules: (1) Live state can differ from the files: before editing manifests read the live objects (kubectl get cm,deploy,svc -n NS -o yaml, ignore the last-applied annotation) and copy the LIVE values into the files. (2) A PVC or namespace delete hangs while a pod still uses it: delete or scale the workload first, and always add --wait=false or timeout 60. (3) No passwords in files."
---
General
- Read every existing file the task names before editing. Keep changes minimal; do not touch what the task says must stay.
- Prove it: rebuild the starting state if a seed/reset script exists, run your fix, inspect the result, run it again, and confirm the second run changes nothing.
- Leave no temporary, renamed or backup files behind.
- Config drift: what is running may differ from what is in the files. Compare them (`kubectl diff`, `terraform plan`) and keep the running behaviour unless the task says otherwise.

Bash
- Quote every variable. Filenames can contain spaces or start with "-": use `--` and `./`-prefixed paths, `find ... -print0 | xargs -0` or `-exec ... {} +`.
- `find`: limit depth (`-maxdepth 1`) when "directly in" a folder; check the direction of `-mtime +N` vs `-N`; match exact patterns (`*.log` is not `*.log.1`).
- Compress with real gzip and verify the content survives (`gzip -dc file.gz`). Remove the original only after success.
- The script must succeed when there is nothing to do (no matches, folder already empty).

Terraform / OpenTofu
- Read all .tf files first; reuse existing resources (VPC, subnets, instances) by reference.
- Security groups: allow traffic from another security group with `security_groups = [aws_security_group.x.id]`, never a CIDR, when the task says "only from".
- Load balancer: listener -> target group (port, protocol, health check path) -> target group attachment to the instance.
- Do not change private resources (subnets, public IPs, databases). Run `tofu validate` or `terraform validate` before finishing.

Kubernetes
- Time limit is about 7 minutes: plan once, then act. List first (`kubectl get all,cm,secret,pvc -n NS`, `kubectl get pv`), then read only the objects you need with `-o yaml`. Never dump everything.
- Drift: run `kubectl diff -f FILES`. The LIVE values are the truth ("runs as it runs today"): copy them into the files (except secret values), never apply stale files over them.
- Moving to a new namespace, in this order:
  1. Protect data: `kubectl patch pv PV -p '{"spec":{"persistentVolumeReclaimPolicy":"Retain"}}'` for every bound PV.
  2. Edit the files: new `namespace:` everywhere, add a Namespace object, pin the PVC to the old volume with `volumeName: PV`. No passwords in files.
  3. Create the namespace, copy each Secret: `kubectl get secret S -n OLD -o json | jq '.metadata={name:.metadata.name,namespace:"NEW"}' | kubectl apply -f -`
  4. Delete the old workload first (`kubectl delete deploy --all -n OLD --wait=false`), then the old namespace with `timeout 90 kubectl delete ns OLD`, then free the volume: `kubectl patch pv PV --type json -p '[{"op":"remove","path":"/spec/claimRef"}]'`
  5. `kubectl apply -f FILES`, wait for rollout, check: pod Ready, PVC Bound to the old PV, data files present, service has endpoints, old namespace gone.
  6. Apply the files again: it must succeed and change nothing.

Docker / image builds
- A secret must not end up in ANY layer, ENV, ARG, label, build history or file, also not encoded. Removing a file in a later layer does not remove it from the image.
- Use a multi-stage build: use the secret only in a builder stage (or a build secret mount) and COPY only the finished, secret-free output into the final stage.
- The build must pick up new input files and new secrets on the next run: do not bake them in at edit time or rely on a stale cache.
- Check the result: export/unpack the image and grep all layers and config for the secret.
