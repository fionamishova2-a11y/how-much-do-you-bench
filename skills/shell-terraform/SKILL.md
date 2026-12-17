---
name: shell-terraform
description: "Use for bash scripts, cron jobs, log cleanup with find, and Terraform or OpenTofu files. Bash rules: (1) find -mtime +7 is older than 7 days; -mtime 7 is exactly 7 and -mtime -7 is newer. (2) File names can hold spaces or start with a dash: never loop over $(find ...). Use find ... -print0 | while IFS= read -r -d '' f, quote every variable and put -- before file names. (3) Touch only what the policy names: -maxdepth 1, -type f, the exact -name. (4) Leave no temp files; a second run must succeed and change nothing. Run it twice and list the result. Terraform rules: (5) Allow traffic from another security group by reference (security_groups or source_security_group_id), never by cidr_blocks, when the task names the source. (6) A load balancer needs its own security group, a target group, an aws_lb_target_group_attachment for the instance and a listener. (7) Leave resources that must stay as they are untouched. (8) Run tofu init -backend=false and tofu validate until it passes; never apply."
---
## Bash and find

- `-mtime +N` older than N days, `-mtime N` exactly N, `-mtime -N` newer.
- Loop safely over file names:

  ```bash
  find "$ROOT" -maxdepth 1 -type f -name '*.log' -mtime +7 -print0 |
  while IFS= read -r -d '' f; do
      gzip -c -- "$f" > "$ARCHIVE/$(basename -- "$f").gz" && rm -- "$f"
  done
  ```

- Quote every variable. A name can hold spaces or start with `-`.
- Delete by age with `find DIR -type f -mtime +90 -delete`.
- After the fix: reset the state, run the script twice, list the tree. The
  second run must exit 0 and change nothing. No temp files stay behind.

## Terraform / OpenTofu

- Check with `tofu init -backend=false -input=false && tofu validate`. Never
  run `apply`; there is no cloud account.
- Security group for a load balancer: ingress 80 from `0.0.0.0/0`, egress all.
- Backend ingress from the load balancer: `security_groups =
  [aws_security_group.alb.id]`, no `cidr_blocks` in that rule.
- `aws_lb` (`internal = false`, `load_balancer_type = "application"`, both
  public subnets), `aws_lb_target_group` (port, protocol, `vpc_id`,
  `health_check`), `aws_lb_target_group_attachment` (instance id, port),
  `aws_lb_listener` (port 80, `default_action` forward).
- Do not change resources the task says must stay as they are.
