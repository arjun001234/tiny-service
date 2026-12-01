# Tiny Service

A small, dependency-free HTTP service packaged for local use. It exposes `GET /health` and `GET /`.

## Run it

Install Docker with the Compose plugin, then run:

```sh
docker compose up --build
```

Open <http://localhost:8000/>. Check health with `curl -i http://localhost:8000/health`; a healthy response is HTTP 200 with `{"status": "ok"}`. Compose marks the container healthy after its health check passes and restarts it if the process exits.

Stop it with `Ctrl+C` (or `docker compose down`). To run the local tests without Docker, use `python3 -m unittest -v`.

## Operations note

I would alert if `/health` checks fail for several consecutive intervals: that catches an unavailable process without paging on a single transient probe failure. A useful next improvement would be structured logs with request IDs, so an operator can trace a failing request across logs.

## What I checked

The unit tests cover the healthy response, the root response, and a missing route. Container startup and Compose health reporting still need a Docker-capable machine because Docker is not available in the environment where this was built.
