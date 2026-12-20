# Troubleshooting matrix

Evidence files are in [`evidence/`](evidence/).

| Symptom | Command | Evidence | Cause | Fix |
|---|---|---|---|---|
| Healthy route returns the right app | `curl --resolve a.lab.test:8443:127.0.0.1 --cacert certs/lab.crt https://a.lab.test:8443/` | [01](evidence/01-healthy-a.txt), [02](evidence/02-healthy-b.txt) | Baseline: Host header matches a server block | None |
| 404 `No route for host` | `curl -H "Host: nope.lab.test" http://127.0.0.1:8080/` | [03](evidence/03-host-mismatch.txt) | Host header matches no `server_name`, so the catch-all answers | Use a configured hostname or fix `--resolve` |
| `SSL certificate problem: self-signed certificate` | `curl --resolve a.lab.test:8443:127.0.0.1 https://a.lab.test:8443/` | [04](evidence/04-untrusted-cert.txt) | Client does not trust the lab cert | Pass `--cacert certs/lab.crt` |
| 502 Bad Gateway | `docker compose logs --tail=20 proxy` | [05](evidence/05-upstream-502.txt), [06](evidence/06-upstream-502-log.txt) | Upstream is stopped, so nginx cannot connect | `docker compose start app-b` |
| Proxy exits: `address already in use` | `sudo ss -ltnp 'sport = :80'` | [07](evidence/07-startup-errors.txt) | A host nginx already owns port 80 | Map `8080:80` or stop the host nginx |
| Proxy exits: `host not found in upstream` | `docker compose logs proxy` | [07](evidence/07-startup-errors.txt) | Nginx resolves upstream names at start; backend is down or the name is wrong | Start backends first, match names in `compose.yaml` and `default.conf` |
| Proxy exits: `unknown "remote" variable` | `docker compose run --rm --no-deps proxy nginx -t` | [07](evidence/07-startup-errors.txt) | Typo for `$remote_addr` | Fix the variable name, re-run `nginx -t` |
| `service "proxy" is not running` | `docker compose ps` | n/a | `exec` needs a running container | Use `docker compose run --rm --no-deps proxy nginx -t` |

## Key distinction

- **502 at request time**: nginx is up, one upstream is down. Other routes keep working.
- **`host not found in upstream` at start**: nginx never starts, so every route is down.
