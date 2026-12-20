# Request path

```mermaid
flowchart LR
    C[Client curl] -->|"HTTPS :8443<br/>Host: a.lab.test"| N{{nginx proxy<br/>:443 in container}}
    C -->|"HTTPS :8443<br/>Host: b.lab.test"| N
    N -->|"server_name a.lab.test<br/>HTTP :5678"| A[app-a]
    N -->|"server_name b.lab.test<br/>HTTP :5678"| B[app-b]
    N -->|"no match"| D[404 catch-all]
```

- TLS end at nginx. Backend talk plain HTTP.
- Nginx pick server block by `Host` header (SNI picks cert).
- Backends sit on `backend` network. No host port.
