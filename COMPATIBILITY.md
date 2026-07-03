# Compatibility

This is the **joblet-admin** web UI (Node/TypeScript). It talks gRPC to the Joblet
server using generated stubs bundled in `proto/`, with the proto version recorded
in `proto/.proto-version` (managed by `scripts/download-proto.js`).

## Match the bundled proto major to your Joblet server

Proto **v1.x** and **v2.x** do **not** interoperate. The admin UI must bundle a
proto whose **major** matches the running Joblet server. The v1 → v2 cutover for
this project landed at **v1.0.6**.

> Release versions are tracked by **git tag**. `package.json`'s `version` is `1.0.0`
> across all tags and is not a useful release marker — use the **git tag**.

## This UI: version → joblet-proto

| joblet-admin (git tag)  | joblet-proto              |
|-------------------------|---------------------------|
| v1.0.3 – v1.0.4         | v1.0.8 (proto **v1**)     |
| v1.0.5                  | v1.0.9 (proto **v1**)     |
| **v1.0.6** (latest tag) | **v2.4.0** (proto **v2**) |
| HEAD (post-v1.0.6)      | v2.5.8                    |

## Full compatibility matrix

RNX ships inside the Joblet repo, so **RNX version == Joblet server version**.

| joblet-admin          | joblet-proto | Joblet server (= RNX) | Python SDK      | MCP Server      |
|-----------------------|--------------|-----------------------|-----------------|-----------------|
| **v1.0.6+** (current) | **v2.x**     | v5.0.2 – v5.6.11      | v2.0.1 – v2.5.1 | v1.1.3+         |
| v1.0.3 – v1.0.5       | v1.x         | v4.5.0 – v5.0.1       | v1.0.7 – v1.1.5 | v1.1.0 – v1.1.2 |

**Recommended current stack:** admin **v1.0.6** (proto v2.x) · Joblet/RNX
**v5.6.11** · SDK v2.5.1 · MCP v1.1.3.

## Notes

- The proto stub (`proto/joblet.proto`) is downloaded/bundled per the version in
  `proto/.proto-version` and regenerated when that version is bumped — it is not a
  git submodule.
- Bump `proto/.proto-version` and regenerate whenever targeting a newer Joblet
  server, keeping the **proto major** aligned with the server.

---
_Last reviewed: 2026-06-27._
