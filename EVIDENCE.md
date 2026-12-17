# Technical Evidence

The following are selected, sanitized excerpts from the executed lab
exercises. They are not complete raw terminal transcripts.

## 1. Docker Engine Verification

Command:

    docker info --format 'OS={{.OSType}} | Architecture={{.Architecture}} | Containers={{.Containers}} | Images={{.Images}}'

Observed output:

    OS=linux | Architecture=x86_64 | Containers=0 | Images=0

## 2. Container Lifecycle

Command:

    docker inspect --format 'Status={{.State.Status}} | ExitCode={{.State.ExitCode}}' lab-hello-world

Observed output:

    Status=exited | ExitCode=0

## 3. Custom Image Build

Command:

    docker image ls lab-web

Verified image tag:

    lab-web:1.0

## 4. Container Networking

Commands:

    docker exec lab-nginx wget -qO- http://lab-custom-web:80
    docker exec lab-custom-web wget -qO- http://lab-nginx:80

Selected response excerpts, respectively:

    <h1>Docker Container Management Lab</h1>
    <h1>Welcome to nginx!</h1>

Both directional connectivity tests succeeded.

## 5. Persistent Storage

A temporary container wrote test data to a named volume.
After that container was removed, a separate container mounted
the volume in read-only mode.

Observed output:

    Docker-volume-persistence-test

## 6. Docker Compose and Reverse Proxy

Command:

    curl.exe --max-time 5 -I http://127.0.0.1:8082

Observed response:

    HTTP/1.1 200 OK

## 7. Simulated Backend Outage

Failure simulation:

    docker compose stop web

Observed client error:

    curl: (28) Operation timed out after 10012 milliseconds with 0 bytes received

Selected NGINX access-log excerpt:

    "HEAD / HTTP/1.1" 499 0

Resolution:

    docker compose start web

Recovery verification:

    HTTP/1.1 200 OK

## 8. Container Security Validation

Default container execution:

    uid=0(root) gid=0(root)

Restricted container execution:

    uid=65534(nobody) gid=65534(nobody) groups=65534(nobody)

Capability and privilege verification:

    CapEff: 0000000000000000
    CapBnd: 0000000000000000
    NoNewPrivs: 1

Network interface verification:

    lo

Intentional write attempt:

    touch: /tmp/lab-security-test: Read-only file system

All tested restrictions behaved as intended.

## Evidence Privacy

Personal usernames, host filesystem paths, unnecessary network
identifiers, and browser telemetry were excluded from this document.

All exercises used a local training environment and fictional data.
