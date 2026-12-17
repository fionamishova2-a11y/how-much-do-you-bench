---
name: secrets-ssh
description: "Use when a secret, key or password must be removed from a Docker image or git history, and for SSH or login problems. (1) Image: every instruction is a layer that keeps its files; rm in a later RUN does not remove them and build args stay in the history. Use a multi-stage build and copy only secret-free results; builds must still decode fresh inputs. Generated files can hold the secret too. (2) Git: deleting the file in a new commit is not enough. Rewrite every branch and tag (git filter-branch --index-filter 'git rm --cached --ignore-unmatch FILE' -- --all), then rm -rf .git/refs/original, git reflog expire --expire=now --all, git gc --prune=now. Keep the other commits and files. (3) Then search the whole final artifact for the value: git grep VALUE $(git rev-list --all); grep -r in the unpacked image. (4) SSH fails: read the log and sshd -T; fix each cause (home and .ssh modes and owner, authorized_keys 600, sshd_config, service). Often several. Never turn off StrictModes or allow password or root login."
---
## Docker image

```dockerfile
FROM base AS build
COPY build.env decode.py data/ ./
RUN python decode.py          # the key is used here and stays in this stage
FROM base
COPY --from=build /srv/result.csv /srv/
```

Check: `docker save IMAGE -o /tmp/i.tar`, unpack every layer, `grep -r VALUE`.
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
