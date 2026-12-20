Generate the lab certificate:

```bash
openssl req -x509 -newkey rsa:2048 -nodes -days 365 \
  -keyout certs/lab.key -out certs/lab.crt \
  -subj "/CN=lab.test" \
  -addext "subjectAltName=DNS:a.lab.test,DNS:b.lab.test"
```
