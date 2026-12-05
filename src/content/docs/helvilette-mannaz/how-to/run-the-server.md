---
title: Run the server
description: Run mannaz serve locally or in a Docker container to publish pages on a schedule and view the read-only operator web interface.
---

This page shows how to run `mannaz serve` to publish documentation on a fixed
interval and inspect the status dashboard in a browser.
The server runs one publish cycle at startup, repeats every `--interval`, writes logs
to stdout, and serves a read-only web interface on `--listen`.

## Before you begin

You need one of the following:

- Go 1.27 or later and `git` to run `bin/mannaz serve` directly.
- Docker to build and run the container image.
- Push access to `naughtian-website` (and read access to project repositories), plus a
  Git author and committer identity for publish commits.

## Run locally

Build the binary and start the server against a local site clone or Git URL:

```shell
make build
bin/mannaz serve --site ../naughtian-website --interval 5m --listen :8080
```

Open `http://127.0.0.1:8080/` in a browser to see the read-only status page, or check
`http://127.0.0.1:8080/healthz` for the health probe (`ok`).

## Run in Docker

Build the container image from the repository root:

```shell
docker build -t helvilette-mannaz:latest .
```

The container runs as non-root user `mannaz`, caches mirrors under `/data/cache`, and
listens on port `8080`.
Provide Git credentials (such as a mounted `.ssh` directory or credential helper) and
Git author identity variables when starting the container:

```shell
docker run -d \
  --name mannaz-serve \
  -p 127.0.0.1:8080:8080 \
  -v mannaz-cache:/data \
  -v ~/.ssh:/home/mannaz/.ssh:ro \
  -e GIT_AUTHOR_NAME="Mannaz Bot" \
  -e GIT_AUTHOR_EMAIL="mannaz@example.invalid" \
  -e GIT_COMMITTER_NAME="Mannaz Bot" \
  -e GIT_COMMITTER_EMAIL="mannaz@example.invalid" \
  helvilette-mannaz:latest \
  serve --site git@github.com:AlexanderSlokov/naughtian-website.git --interval 5m --listen :8080 --cache /data/cache
```

Check the container logs with `docker logs -f mannaz-serve`.

## Security note

The web interface is strictly read-only (`GET` requests only) and shows repository
names, commit IDs, drift paths, and recent logs.
Bind `--listen` to `127.0.0.1:8080` or place it behind an authenticated reverse proxy
when hosting on a public machine.

## What's next

- [Publish the site](/helvilette-mannaz/how-to/publish-the-site/) shows how to configure
  `mannaz.yaml` and resolve site drift.
