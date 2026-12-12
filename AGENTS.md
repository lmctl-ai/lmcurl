# AGENTS.md

lmcurl: libcurl-backed HTTP downloader host for lmscript/lmcode (C++/CMake), used together with lmhtml, lmplot and lmdraw in the example stories.

## Relationships

```repo-map
repo: lmctl-ai/lmcurl
depends_on: lmctl-ai/lmcode-cpp, lmctl-ai/lmhtml   # lmcode-cpp: sdk.lock pin; lmhtml: test.sh:45 optional host for the web examples
tests: lmctl-ai/lmldap   # ci.yml ldap-integration job
dependents: lmctl-ai/lmwebtest
```

## Start here

- Read `durable-memory/index.md` first (purpose, decisions, build/test, gotchas, open items).
- Code in `cpp/`, DSL schema in `schema/`, examples in `examples/`, tests in `tests/`, docs in `docs/`.

## Build and test

- `make test` (runs deps sync on Linux, `scripts/sync-sdk.sh --verify`, CMake/Ninja build, then `test.sh`).
- `./test.sh` uses a loopback mock site only; `LMCURL_LIVE=0` keeps tests offline.
- Pins: `deps.lock` (curl, openssl, nghttp2, zlib archives) and `sdk.lock` (lmcode-cpp).

## Rules for agents

- Do not change lock files or vendored SDK bytes by hand; use the sync scripts.
- Keep tests offline; redact secrets in output and reports.
- Do not touch `.github/workflows` unless asked. Never commit secrets.
- Documentation: Markdown, no emoji, no transcripts.
