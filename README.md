[![ReadyStack](https://readystack.dev/logo.svg)](https://readystack.dev)

**Stable, Open-source Releases, Automated** · [readystack.dev](https://readystack.dev)

[![Docker Hub](https://img.shields.io/badge/Docker%20Hub-readystack%2Fredash-2496ED?logo=docker&logoColor=white)](https://hub.docker.com/r/readystack/redash) [![Docker pulls](https://img.shields.io/docker/pulls/readystack/redash)](https://hub.docker.com/r/readystack/redash)

# Redash: ReadyStack build kit

The offline build kit for the Docker image `readystack/redash:v26.9.0-CE-ubuntu24.04-r12`. It holds what the image is built from (upstream source, base images, toolchain, pinned dependencies) and the documents, so the image can be rebuilt with no network access (`docker build --network=none`).

- Release: [v26.9.0-CE-ubuntu24.04-r12](https://github.com/readystack-dev/redash/releases/tag/v26.9.0-CE-ubuntu24.04-r12)
- Image: [`docker.io/readystack/redash:v26.9.0-CE-ubuntu24.04-r12`](https://hub.docker.com/r/readystack/redash/tags), manifest digest `sha256:933e2971c37f5fcf8d1c85f1298cfda5862068a567d8ed29b056545e73f8e921`
- Product page: https://readystack.dev/products/redash
- Defects: this repository's Issues (defects recorded from 25 November 2026 on) and https://readystack.dev/defects.html?product=redash

## The image

ONE product container (supervisord runs the gunicorn web server [:5000] + an RQ worker listening on all six queues + the RQ scheduler) PLUS two required datastore sidecars the customer provides: PostgreSQL and Redis. NOT self-contained. This LEAN CE image ships the MAIN dependency set only: the ~45 optional datasource drivers of upstream's all_ds group (snowflake, cassandra, mysqlclient, pandas, etc.), the GPL-conflicting ldap3 extra, and the proprietary msodbcsql18/Simba ODBC drivers are NOT included — query runners degrade gracefully (a runner is enabled only when its Python driver imports). PostgreSQL/JSON/URL/Prometheus/Elasticsearch/ClickHouse-class runners work out of the box; MySQL and CSV are not available (their drivers, mysqlclient and pandas, are in all_ds), and the Microsoft SQL Server (ODBC) and Databricks types are listed (their Python driver, pyodbc, is installed) but cannot connect, because no ODBC driver is installed.

## Who uses Redash and why

Analysts and engineers who write SQL and want to share the results with the rest of their organisation.

Redash connects to many data sources. Users write SQL and other queries in the browser, turn the results into visualisations and dashboards, schedule refreshes and set alerts.

A typical use: An analyst keeps answering the same questions about weekly sign-ups. In Redash she writes the query once, charts it, adds it to a team dashboard that refreshes on a schedule, and sets an alert that notifies her when sign-ups fall below an expected level.

From the upstream project's own description: https://github.com/getredash/redash.

Redash is distributed under its upstream licence (BSD-2-Clause); the kit contains upstream's source under that licence, and each vendored component under its own.

## Download

From the [v26.9.0-CE-ubuntu24.04-r12 release](https://github.com/readystack-dev/redash/releases/tag/v26.9.0-CE-ubuntu24.04-r12): `ReadyStack-redash-v26.9.0-CE-ubuntu24.04-r12.tar.gz` (692.7 MB), SHA-256 `bb0de703734f6f1f07fd5ebf3f5ac1222470c0fa2059ca5061ee9cc4a628a656`.

```sh
sha256sum --check --ignore-missing SHA256SUMS
```

## Verify and rebuild

The rebuild statement is signed with the ReadyStack release key. Check the signature before you rely on it:

```sh
cosign verify-blob --key https://readystack.dev/keys/cosign.pub \
  --bundle ReadyStack-redash-v26.9.0-CE-ubuntu24.04-r12.rebuild.json.sigstore ReadyStack-redash-v26.9.0-CE-ubuntu24.04-r12.rebuild.json
```

Unpack with `-p` so file modes are kept, then follow the kit's own README.md and docs/REBUILD.md:

```sh
tar -xpzf ReadyStack-redash-v26.9.0-CE-ubuntu24.04-r12.tar.gz
cd v26.9.0-CE-ubuntu24.04-r12
less README.md docs/REBUILD.md
```

The build trail (`ReadyStack-redash-v26.9.0-CE-ubuntu24.04-r12.trail.json`, signed the same way, and its Markdown copy) records how this release was built and checked.

## This repository

`recipe/` holds the kit's recipe files (Dockerfiles, build scripts, pins) as published at https://readystack.dev/products/redash/recipe. The complete kit is the release download. Each release is a tag here. How to report a vulnerability: [SECURITY.md](SECURITY.md).

## About ReadyStack

**Stable, Open-source Releases, Automated.** ReadyStack releases popular open-source apps every week with every available critical and high security fix applied, plus full documentation, reference data, tests and a build recipe that recreates each release bit-for-bit. Each release is rebuilt from its pinned inputs with the network off, checked against its published digest, signed, and scanned and graded again every day. The images and build kits are free, and ReadyStack is soon to be a nonprofit.

[readystack.dev](https://readystack.dev) · [All products](https://readystack.dev/products.html) · [Build kits on GitHub](https://github.com/readystack-dev) · [Defect log](https://readystack.dev/defects.html) · contact@readystack.dev

— ReadyStack · https://readystack.dev
