---
name: secrets-ssh
description: "Use to remove a secret from a Docker image or git history, and for SSH login problems. (1) Image: every layer keeps its files, a later rm does not remove them, build args stay in the history. Use a multi-stage build and copy only secret-free results; builds must still decode fresh inputs. Generated files can hold the secret too. (2) Git: a new commit that deletes it is not enough. Rewrite every branch and tag: git filter-branch -f --tree-filter 'if [ -f FILE ]; then sed -i s/VALUE/REDACTED/g FILE; fi' --tag-name-filter cat -- --all. Then rm -rf .git/refs/original, git reflog expire --expire=now --all, git gc --prune=now. Keep the other commits; code must still work. (3) Then search: timeout 60 grep -r VALUE in the app folders or the unpacked image, never in / (hangs in /proc); git grep VALUE $(git rev-list --all). (4) SSH fails: read the log and sshd -T; fix each cause (modes and owner of home, .ssh and authorized_keys; sshd_config; service). Never turn off StrictModes or allow password or root login."
---
## Docker image

```dockerfile
FROM base AS build
COPY build.env decode.py data/ ./
RUN python decode.py          # the key is used here and stays in this stage
FROM base
COPY --from=build /srv/result.csv /srv/
```

Check: `docker save IMAGE -o /tmp/i.tar`, unpack every layer into /tmp, `timeout 60 grep -r VALUE /tmp/unpacked`. Never `grep -r VALUE /`: it hangs in /proc.
A file the build writes (a settings dump, a report header) can carry the key.

## Git history

```bash
git filter-branch -f --index-filter 'git rm --cached --ignore-unmatch path/to/file' -- --all
rm -rf .git/refs/original
git reflog expire --expire=now --all
git gc --prune=now --aggressive
git grep VALUE $(git rev-list --all)     # must print nothing
```

If the secret is a line inside a file that must stay, use
`--tree-filter "sed -i 's/VALUE/REDACTED/' file"` instead. Tags move with
`--tag-name-filter cat`.

## SSH

`sshd -t`, `sshd -T | grep -i -E 'permit|password|pubkey|allow|strict'`, the
auth log, `ls -ld ~ ~/.ssh ~/.ssh/authorized_keys`. Home not group-writable,
`.ssh` 700, `authorized_keys` 600, owned by the user. Fix what is wrong; do not
relax the checks.
