---
name: infra
description: Use for bash scripts, cron/log jobs, Terraform/OpenTofu, Kubernetes manifests or kubectl, Dockerfiles and image builds, and secrets in builds or deployments.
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
- First `kubectl get all,cm,secret,pvc,pv,ingress -n <ns> -o yaml` and read it all.
- The live cluster can differ from the files (someone patched it by hand). Run `kubectl diff -f <files>` before applying. "Runs as it runs today" means the LIVE values are the truth: copy them into the files, never apply stale files over them.
- Data on volumes must survive: PVCs are namespaced, PVs are not. Before deleting a PVC or namespace, set the PV `persistentVolumeReclaimPolicy: Retain`, then clear its `claimRef` so a new PVC in the new namespace can bind the same PV. Verify the files are still there.
- Secrets: never write passwords into manifest files. Copy the Secret with kubectl (get -o json, change namespace, strip uid/resourceVersion, apply) and only reference it by name in the files.
- Manifests in the repo must still apply cleanly afterwards: update `namespace:` everywhere, include a Namespace object, then run the deploy command again to prove it.
- Delete the old namespace last, after verifying the new one works (pods Ready, service has endpoints).

Docker / image builds
- A secret must not end up in ANY layer, ENV, ARG, label, build history or file, also not encoded. Removing a file in a later layer does not remove it from the image.
- Use a multi-stage build: use the secret only in a builder stage (or a build secret mount) and COPY only the finished, secret-free output into the final stage.
- The build must pick up new input files and new secrets on the next run: do not bake them in at edit time or rely on a stale cache.
- Check the result: export/unpack the image and grep all layers and config for the secret.
