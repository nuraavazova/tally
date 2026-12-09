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
