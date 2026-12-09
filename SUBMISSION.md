# tally - Nura Avazova

- VM user / port: student01 / 8101
- Live: http://52.147.206.234:8101
- Last green pipeline run that deployed: https://github.com/nuraavazova/tally/actions/runs/48216041136
- tally-check score: 33/33 (full output below)

## Reflection (150 words max each)

### 1. The path of one vote, from a phone to the database file

The phone's browser sends an HTTP POST under `/api/polls/<id>/` over the internet to
`52.147.206.234:8101`. On the VM, my rootless Docker's port forwarder passes port 8101 to
port 8080 inside the container `tally`. There nginx is the first program that sees it: it checks
the body size (max 16k, else 413) and the write rate limit (else 429), adds the security headers,
and because the path starts with `/api/`, proxies it to `127.0.0.1:8000`. uvicorn (FastAPI) on
the container's loopback validates the vote and writes it with SQL into `/data/tally.db`, a SQLite
file on the named volume `tally-data`. The answer travels back the same way. Only 8101→8080 is
published; port 8000 exists only inside the container.

### 2. Why only nginx faces the outside (API on 127.0.0.1:8000)

One door, guarded. nginx is a hardened edge server: it enforces the body limit, the rate limits,
blocks `/api/docs` and dotfiles, hides its version and adds CSP, X-Frame-Options, nosniff,
Referrer-Policy and Permissions-Policy on every response. The API binds to 127.0.0.1, so it is
unreachable from outside the container; even the VM cannot reach it, and every request has to pass
nginx. If port 8000 were published, an attacker would skip all of that: unlimited votes and
unlimited guesses at the admin token (no 429), unlimited body sizes, no security headers, the
API's own error pages and server details, and direct access to every endpoint, including any we
meant to hide. Defence in depth means the app team's code is never the first line of defence.

### 3. What happens to the polls when the pipeline deploys

Nothing: they survive, because the data is not in the container. The deploy runs
`docker rm -f tally` and a new `docker run` from a new image, but always with
`-v tally-data:/data`, so the new container mounts the same SQLite file. Proof from the VM
after the pipeline deployed commit 91c7fe9:

```
$ docker ps --format '{{.Names}}  {{.Image}}  {{.Status}}'
tally  ghcr.io/nuraavazova/tally:91c7fe919682c4e429a994f99aae55baa16e106c  Up 4 minutes (healthy)
$ curl -s http://127.0.0.1:8101/api/polls
[{"id":1,"question":"who am I","closed":false,"created_at":"2026-12-09T02:22:53.164000Z","total_votes":1}]
$ curl -s http://127.0.0.1:8101/api/version
{"app":"tally","version":"1.4.0","commit":"91c7fe9...","started_at":"2026-12-09T02:50:18+00:00"}
$ docker volume ls
local     tally-data
```

The poll was created at 02:22 on the hand-built image `tally:manual`; the container now running
was started by the pipeline at 02:50 from a different image. Same poll, same vote. tally-check B3 agrees.

### 4. The client IP in my nginx access log, and what it means for my rate limit

```
$ docker logs tally | grep -v 127.0.0.1 | awk '{print $1}' | sort | uniq -c
    220 172.17.0.1
```

Every request, mine, tally-check's and anyone's from the internet, appears to come from
`172.17.0.1`, the Docker network gateway. With rootless Docker the published port goes through a
userspace port forwarder, so the packet reaches nginx from the gateway, not from the real client.
So `limit_req_zone $binary_remote_addr` puts everyone in one bucket: the "2 writes/s per client"
limit is really 2 writes/s for the whole internet. At the all-hands, many simultaneous voters
would get 429s, and one attacker flooding votes would block everybody else. It still protects the
server, but not fairness. Fixes: keep the client IP (a front proxy that sets X-Forwarded-For plus
nginx `set_real_ip_from`/`real_ip_header`, or a port driver that preserves the source IP), then
limit on the real address.

### 5. A gate that failed, what it found, how I fixed it

Honestly, no gate failed on my code: the pull request and the run on main were green the first
time. The known trap was handled before the gate could hit it: pip's own vendored libraries
(urllib3, setuptools) carry HIGH CVEs, so my Dockerfile removes pip in both stages (and runs
`apk upgrade`) instead of lowering `--severity` or adding `--exit-code 0`. I scanned the image
locally with Trivy before pushing: 0 HIGH/CRITICAL on alpine 3.25 and all 14 Python packages. The gates are real
gates: no `|| true`, no `continue-on-error`, and the build `needs:` all four of them, so a red
pytest, gitleaks, semgrep or Trivy stops the image from ever being built, pushed or deployed.

### 6. Rotating ADMIN_TOKEN with minimal downtime

A container keeps the environment it started with, so `docker restart` is not enough; it must be
recreated. On the VM:

1. `source ~/.lab.env && cd ~/tally && umask 077 && cp .env .env.bak`
2. Write the new file and swap it in atomically (mode stays 600):
   `{ echo "APP_PORT=$APP_PORT"; echo "ADMIN_TOKEN=$(openssl rand -hex 24)"; } > .env.new && mv .env.new .env`
3. `IMG=$(docker inspect -f '{{.Config.Image}}' tally)` (keep the same image)
4. `docker rm -f tally`, then the same `docker run ... --env-file ~/tally/.env "$IMG"`
   (or re-run the latest deploy job on main, which recreates it)
5. Wait until `docker inspect` says healthy, `curl -fs .../api/healthz`, then `shred -u .env.bak`.

Downtime is only the seconds between `rm -f` and healthy; the old token dies when the new container
starts. If the token leaked, rotate first, clean up after.

## tally-check output

```text
tally-check 3.0 · user student01 · http://127.0.0.1:8101 · 2026-12-09 03:28 UTC

1. Front door: nginx
  PASS  F1  your port 8101 answers (HTTP)
  PASS  F3  Server header hides the version (nginx)
  PASS  F4  the tally front end (web/) is served, with correct content types
  PASS  F5  poll pages (/p/<id>) are routed to poll.html
  PASS  F6  /api/ reaches the API, and the API reaches its database
  PASS  F7  the interactive API docs are not public (404/404)

2. Security headers (checked on /, /api/healthz and /app.js)
  PASS  H2  X-Content-Type-Options: nosniff
  PASS  H3  clickjacking blocked (X-Frame-Options or CSP frame-ancestors)
  PASS  H4  Referrer-Policy
  PASS  H5  Content-Security-Policy, no unsafe-inline / unsafe-eval
  PASS  H6  Permissions-Policy

3. Limits and speed
  PASS  L1  a 1 MB request body is refused (413)
  PASS  L2  a normal page load is not rate-limited (200 200 200 200)
  PASS  L3  a flood of 60 votes is rate-limited (54 x 429)
  PASS  L4  text assets are gzip-compressed
  PASS  L5  static assets are cacheable (max-age=3600)

4. The container (your Docker daemon)
  PASS  C1  the container tally is running
  PASS  C2  it has a healthcheck and is healthy
  PASS  C3  one door: only tally publishes a port, and it is 8101
  PASS  C4  it runs as a non-root user (10001:10001)
  PASS  C5  it is locked down (read-only, cap-drop ALL, no-new-privileges)
  PASS  C6  it has a memory limit (256 MB) and a pids limit (100)
  PASS  C7  it restarts by itself (unless-stopped)
  PASS  C8  the data lives on the volume tally-data at /data (/data/tally.db)
  PASS  C9  its logs are rotated (max-size 10m)
  PASS  C10  no secrets baked into the image
  PASS  C11  the image is tagged with a commit SHA (9bac42a28f55)

5. Your data (SQLite)
  PASS  B1  the database file passes an integrity check
  PASS  B2  ADMIN_TOKEN is strong (48 characters), and ~/tally/.env is private (600)
  PASS  B3  1 of 1 polls are older than the container's last start (0h 14m ago): the data survives

6. Delivery
  PASS  D1  the live API reports its commit (9bac42a28f55)
  PASS  D2  the image carries OCI labels (source + revision = live commit)
  PASS  D3  live = latest main (9bac42a28f55): the pipeline shipped it
  info  D4  your images use 111.6MB of the shared disk

Bonus (not in the score: the brief's bonus list, so you know where you stand)
  no    X1  a backup: no ~/backups folder
        how: mkdir -p ~/backups && chmod 700 ~/backups; docker exec tally python -m app.dbtool dump | gzip > ~/backups/tally-$(date +%F-%H%M).sql.gz
  no    X2  nightly backups from your crontab
        how: crontab -e: the dump line above at 02:30 (write % as \%), keep the newest 7

7. Pre-review of your repo and pipeline (not scored: the instructor still reads them)
  reviewing https://github.com/nuraavazova/tally @ main (9bac42a28f55)
  PASS  R1  Dockerfile (Dockerfile): pinned base, non-root USER, HEALTHCHECK, nginx inside, no secrets, .dockerignore
  PASS  R2  ci-cd.yml job 'deploy': docker run --name tally with one door, a named volume, --memory 256 MB, locked down, secrets via --env-file, waits until healthy
  PASS  R3  nginx (nginx/nginx.conf): server_tokens off, body + rate limits, no location drops the security headers
  PASS  R4  docs/RUNBOOK.md covers setup, deploy, roll back and token rotation (1064 words)
  PASS  R5  no secret in your git history (gitleaks, whole history)
  FAIL  R6  SUBMISSION.md is missing: tally-check output
        fix: fill in every line of the template in PROJECT.md
  PASS  P1  the pipeline runs on pull requests (ci-cd.yml) and on pushes (ci-cd.yml)
  PASS  P2  pytest runs (job 'test')
  PASS  P3  gitleaks scans the whole history (job 'secret-scan', fetch-depth: 0)
  PASS  P4  semgrep fails the job on findings (job 'sast')
  PASS  P5  Trivy fs fails on HIGH/CRITICAL (job 'deps')
  PASS  P6  Trivy scans the image and fails on HIGH/CRITICAL (job 'build')
  PASS  P7  no gate is bypassed (no || true, continue-on-error, --exit-code 0)
  PASS  P8  deploy job 'deploy' runs only for main, after every gate, and the VM only pulls
  PASS  P9  SSH uses a key from secrets and a pinned host key
  PASS  P10  after the deploy, health and the live commit are checked
  PASS  P11  every action is pinned to a full SHA, and permissions: are least-privilege
  PASS  P12  the last pipeline run on main passed (ci-cd.yml)

Score: 33/33  (graded)
Pre-review: 17/18  (not scored: it shows what a reviewer will look for)
Everything passes. Ship it.

TALLY-CHECK-BEGIN v=3.0 user=student01 port=8101 score=33/33 review=17/18 commit=9bac42a28f55d5ba598508ac3a78d45ffa2378e4 at=2026-12-09T03:29:01Z
F1=PASS
F3=PASS
F4=PASS
F5=PASS
F6=PASS
F7=PASS
H2=PASS
H3=PASS
H4=PASS
H5=PASS
H6=PASS
L1=PASS
L2=PASS
L3=PASS
L4=PASS
L5=PASS
C1=PASS
C2=PASS
C3=PASS
C4=PASS
C5=PASS
C6=PASS
C7=PASS
C8=PASS
C9=PASS
C10=PASS
C11=PASS
B1=PASS
B2=PASS
B3=PASS
D1=PASS
D2=PASS
D3=PASS
X1=no
X2=no
R1=PASS
R2=PASS
R3=PASS
R4=PASS
R5=PASS
R6=FAIL
P1=PASS
P2=PASS
P3=PASS
P4=PASS
P5=PASS
P6=PASS
P7=PASS
P8=PASS
P9=PASS
P10=PASS
P11=PASS
P12=PASS
TALLY-CHECK-END
```
