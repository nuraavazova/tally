# tally: runbook

Who this is for: whoever is on call for tally. Everything below was run on the
real system. The golden rule: **production changes only through the pipeline.**
Nobody SSHes in to "just fix it"; the exceptions (secrets, emergencies) are listed here.

## What runs where

| Where | What |
|---|---|
| GitHub `nuraavazova/tally` | code + `.github/workflows/ci-cd.yml` (gates → build → scan → GHCR → deploy) |
| GHCR `ghcr.io/nuraavazova/tally:<commit-sha>` | the images, one per commit, private |
| VM `52.147.206.234`, user `student01` | rootless Docker, one container `tally`, port **8101** |
| Container `tally` | nginx on :8080 (published as 8101) → API on 127.0.0.1:8000 (not published) |
| Volume `tally-data` → `/data/tally.db` | **all the data** (SQLite). Outlives every container |
| `~/tally/.env` on the VM (chmod 600) | `APP_PORT`, `ADMIN_TOKEN`: the only app secret. Never in git, never in the image |
| GitHub secrets `VM_SSH_KEY`, `VM_KNOWN_HOSTS` | the pipeline's deploy key + the VM's pinned host key |
| GitHub variables `VM_HOST`, `VM_USER` | `52.147.206.234`, `student01` |

Live: http://52.147.206.234:8101 · Health: `/api/healthz` · Live commit: `/api/version`

## First-time setup (once)

**1. VM account.** Verify the host key before the first login:

```bash
ssh-keyscan -t ed25519 52.147.206.234 | ssh-keygen -lf -
# must be SHA256:m+ZH9GtMgPKobuIw3blmBEUzNftmGICubmCno82OKeE
ssh student01@52.147.206.234
passwd                                   # replace the initial password at once
echo https://github.com/nuraavazova/tally > ~/.tally-repo
```

**2. The app secret, on the VM only:**

```bash
mkdir -p ~/tally && cd ~/tally
umask 077
cat > .env <<EOF
APP_PORT=$APP_PORT
ADMIN_TOKEN=$(openssl rand -hex 24)
EOF
ls -l .env                               # -rw------- : owner only
```

**3. The deploy key, made on a laptop (never on the VM):**

```bash
mkdir -p ~/.tally-deploy && chmod 700 ~/.tally-deploy && cd ~/.tally-deploy
ssh-keygen -t ed25519 -N "" -C tally-deploy -f tally_deploy
ssh student01@52.147.206.234 "mkdir -p ~/.ssh; chmod 700 ~/.ssh; cat >> ~/.ssh/authorized_keys; chmod 600 ~/.ssh/authorized_keys" < tally_deploy.pub
ssh -i tally_deploy -o IdentitiesOnly=yes student01@52.147.206.234 'echo key works'
ssh-keyscan -t ed25519 52.147.206.234 > vm_known_hosts
ssh-keygen -lf vm_known_hosts            # same fingerprint as step 1
```

Then GitHub → Settings → Secrets and variables → Actions:
secrets `VM_SSH_KEY` (`pbcopy < tally_deploy`) and `VM_KNOWN_HOSTS` (`pbcopy < vm_known_hosts`),
variables `VM_HOST=52.147.206.234`, `VM_USER=student01`. Then:

```bash
pbcopy < /dev/null && rm ~/.tally-deploy/tally_deploy   # GitHub holds the only copy
```

**4. First deploy:** merge to `main` (below). The first push creates the GHCR package.

## Deploy (the normal way)

1. Work on a branch, open a pull request. The gates run: **pytest, gitleaks (full history),
   semgrep, Trivy fs**, then the image build and the **Trivy image** gate. A PR never deploys.
2. All green → merge to `main`. The pipeline pushes the scanned image `tally:<sha>` to GHCR,
   then over SSH (deploy key + pinned host key) the VM: logs in to GHCR, pulls that tag, logs out,
   `docker rm -f tally`, `docker run` (below), waits until healthy, and proves
   `/api/healthz` = 200 and `/api/version` = the commit. Any failure fails the job.
3. Check: `curl -s http://52.147.206.234:8101/api/version`, or `tally-check` on the VM.

The container the pipeline runs (same flags if you ever have to run it by hand):

```bash
source ~/.lab.env
docker run -d --name tally -p "$APP_PORT:8080" -v tally-data:/data --env-file ~/tally/.env \
  --read-only --tmpfs /tmp --cap-drop ALL --security-opt no-new-privileges:true \
  --memory 256m --pids-limit 100 --restart unless-stopped \
  --log-opt max-size=10m --log-opt max-file=3 ghcr.io/nuraavazova/tally:<sha>
```

## Roll back

**Preferred: revert and push.** It keeps git history = what's live, and the revert goes
through every gate again:

```bash
git revert <bad-commit-sha>
git push origin main                     # pipeline deploys the previous code as a new commit
```

**Faster, in an emergency: redeploy an earlier good image.** GitHub → Actions → the last good
run on `main` → **Re-run jobs**. Its deploy pulls *that* run's image (`tally:<old-sha>`,
still in GHCR) and proves it. Live will then differ from `main` (tally-check D3) until you
revert or fix forward. Do that next.

Data is not touched by a rollback: it lives on `tally-data`, not in the image.

## Rotate `ADMIN_TOKEN` (seconds of downtime)

A container keeps the environment it started with, so `docker restart` is **not** enough:
the container must be recreated. On the VM:

```bash
source ~/.lab.env && cd ~/tally
umask 077
cp .env .env.bak                                          # the old one, in case the new start fails
{ echo "APP_PORT=$APP_PORT"; echo "ADMIN_TOKEN=$(openssl rand -hex 24)"; } > .env.new
mv .env.new .env                                          # atomic swap, still mode 600
IMG=$(docker inspect -f '{{.Config.Image}}' tally)        # keep the same image
docker rm -f tally
docker run -d --name tally -p "$APP_PORT:8080" -v tally-data:/data --env-file ~/tally/.env \
  --read-only --tmpfs /tmp --cap-drop ALL --security-opt no-new-privileges:true \
  --memory 256m --pids-limit 100 --restart unless-stopped \
  --log-opt max-size=10m --log-opt max-file=3 "$IMG"
docker inspect -f '{{.State.Health.Status}}' tally        # repeat until healthy
curl -fs http://127.0.0.1:$APP_PORT/api/healthz && shred -u .env.bak
```

Downtime is the gap between `rm -f` and healthy (a few seconds). The old token stops working
the moment the new container starts. Alternative without typing `docker run`: update `.env`,
then GitHub → Actions → latest run on `main` → **Re-run jobs** (the deploy recreates the container).
If the token ever leaked (chat, screenshot, git): rotate **first**, clean up second.

## Rotate the deploy key

Make a new key on a laptop (setup step 3), append its `.pub` to `~/.ssh/authorized_keys`,
replace the `VM_SSH_KEY` secret, run a deploy, then delete the old key's line from
`authorized_keys`. Never copy or restore an old private key.

## Troubleshooting

| Symptom | Look at | Usual cause |
|---|---|---|
| container exits at start | `docker logs tally` | `.env` missing or token < 16 chars; volume missing |
| 502 from nginx | `docker logs tally` | API still starting, or crashed |
| health `starting` for long | `docker inspect tally` | wait ~20 s (start-period); else logs |
| polls gone | `docker volume ls` | typo in `-v`, or someone ran `docker volume rm` / `prune --volumes` |
| deploy: `Host key verification failed` | `VM_KNOWN_HOSTS` secret | empty/wrong, or the VM's key changed: **stop and verify** |
| deploy: `denied` on pull | GHCR package settings | package not linked to the repo / no `packages: read` |

**Never:** `docker volume rm tally-data`, `docker system prune --volumes` (that *is* the database).
