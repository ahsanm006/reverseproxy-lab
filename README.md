# Reverse Proxy Route Lab

Nginx routes two local hostnames (`a.lab.test`, `b.lab.test`) to two separate backends over HTTPS. The lab also shows how to tell a hostname mismatch from an unavailable upstream.

## Run

```bash
mkdir -p certs
# Create the test certificate (see certs/README.md)
docker compose up -d
docker compose ps
```

Host ports are `8080` (HTTP) and `8443` (HTTPS). Port 80 was taken by a host nginx.

## Verify

```bash
# Routing by hostname
curl --resolve a.lab.test:8443:127.0.0.1 --cacert certs/lab.crt https://a.lab.test:8443/   # Hello from APP-A
curl --resolve b.lab.test:8443:127.0.0.1 --cacert certs/lab.crt https://b.lab.test:8443/   # Hello from APP-B

# Hostname mismatch
curl -H "Host: nope.lab.test" http://127.0.0.1:8080/    # 404 No route for host

# Upstream failure
docker compose stop app-b
curl -i --resolve b.lab.test:8443:127.0.0.1 --cacert certs/lab.crt https://b.lab.test:8443/   # 502
docker compose start app-b
```

## Request path

```mermaid
flowchart LR
    C[Client curl] -->|"HTTPS :8443<br/>Host: a.lab.test"| N{{nginx proxy<br/>:443 in container}}
    C -->|"HTTPS :8443<br/>Host: b.lab.test"| N
    N -->|"server_name a.lab.test<br/>HTTP :5678"| A[app-a]
    N -->|"server_name b.lab.test<br/>HTTP :5678"| B[app-b]
    N -->|"no match"| D[404 catch-all]
```

More detail: [docs/routing.md](docs/routing.md)

## Documentation

- [Troubleshooting matrix](docs/troubleshooting.md)
- [Captured evidence](docs/evidence/)

## What I learned

Working on this project helped me understand how Nginx handles incoming requests and how small configuration differences can affect routing and service availability.

A few things I learned along the way:

- **How Nginx handles hostnames:** Nginx uses the incoming `Host` header to select the matching server block. For HTTPS, the certificate is selected earlier using SNI (Server Name Indication).

- **Why a default server matters:** Setting up a catch-all `default_server` gives unmatched requests a predictable place to go. It also makes hostname mismatches easier to identify instead of accidentally serving the wrong site.

- **How Nginx handles upstream services:** Nginx resolves statically configured upstream hostnames when it loads its configuration. If a backend is unavailable after Nginx has started, requests can return a `502 Bad Gateway`. If an upstream hostname cannot be resolved during startup, Nginx may fail to start.

- **Testing hostname routing:** I used `curl --resolve` to send requests to a specific IP while keeping the intended hostname. This made it possible to test host-based routing without changing `/etc/hosts`.

- **Troubleshooting matters as much as configuration:** Checking Nginx configuration, reading access and error logs, and testing backend availability helped me understand where a routing problem was actually occurring.

The main takeaway was that getting a reverse proxy running is only part of the job. Understanding how requests reach the backend, and what happens when something goes wrong, is just as important.
