# devsystem-web: the real control panel backend (#382). Built from this repo's
# root so it can pull in ../pipeline (a path dependency) and ../runs (the actual
# git-tracked run data every run lives in).
FROM rust:1.100.1-slim-trixie@sha256:bdf548b9314415469f081d13981d641e7720fb716ca288af2006993cdf8fd819 AS builder
WORKDIR /work
COPY pipeline ./pipeline
COPY web ./web
# Real fix (2026-08-05): this RUN had no BuildKit cache mount at all, so every
# single build recompiled the entire dependency tree (ct-common, axum, tokio,
# reqwest, ...) from scratch, and BuildKit cached that whole multi-GB layer as
# a fresh, non-deduplicated blob every time -- the actual root cause of this
# host's recurring disk-fill-to-critical pattern this session (manually
# `docker builder prune`d back to healthy repeatedly; every one of those
# prunes reclaimed 14-25GB). Cache mounts for the cargo registry and target
# dir (same established pattern as the sibling CADS-a2a-demo/CADS-auction-demo
# repos' own Dockerfiles on this host) let cargo actually reuse unchanged
# dependency artifacts across builds instead of rebuilding and re-caching them
# every time -- a cache mount's contents don't persist into the final image on
# their own, so the compiled binary is copied out to a normal path (/tmp)
# inside the same RUN step, before the mount disappears. `--jobs 1`: this
# host has zero swap and has frozen before under concurrent heavy builds
# (confirmed by CADS-a2a-demo's own Dockerfile comment, same host, same
# constraint) -- not worth risking here for a small speed gain.
# #48 slice 6: also build the real github_issue_channel_client binary into this
# same image -- approve_issue_proposal shells out to it (as a subprocess, same
# process this container already runs) to relay an approved issue through the
# separate, isolated github_issue_channel_handler agent instead of POSTing to
# GitHub directly. Built from the same pipeline/ checkout, same cache mounts,
# in the one cargo invocation so this doesn't double the dependency-compile cost.
#
# Real bug found and fixed (2026-08-05, same day as the cache mount above was
# added): the cache mount below targets /work/target, but neither `cargo build
# --manifest-path web/Cargo.toml` nor `--manifest-path pipeline/Cargo.toml`
# writes there by default -- each defaults to <manifest-dir>/target
# (/work/web/target, /work/pipeline/target), confirmed directly against the
# cp commands below, which have always read from exactly those paths, never
# from /work/target. The mount was caching an empty, unused directory --
# compiled artifacts (the expensive part, all the real rustc invocation time)
# were never actually persisted across builds, only the registry cache mount
# (crate source downloads) was doing anything. CARGO_TARGET_DIR redirects both
# cargo invocations' real output to the one directory the mount actually is.
ENV CARGO_TARGET_DIR=/work/target
#
# Real gap found and fixed (2026-08-06, issue #14): devsystem_document_extraction_client
# (extract_via_channel's own real subprocess -- upload_rag_file's fallback path
# when RAG_UNSTRUCTURED_API_KEY isn't configured) was never built into this
# image at all -- the code path existed and was even hermetically tested, but
# a real deployment would have hit "could not run the document-extraction
# channel client: No such file or directory" the moment DOCUMENT_EXTRACTION_*
# was ever fully configured, since the binary genuinely didn't exist in the
# container. Same fix shape as github_issue_channel_client below.
# Real gap found live (2026-08-06, mutation-testing the incompetent-agent
# stress harness): the cache mounts below are keyed to THIS Dockerfile, not to
# any one invocation of it -- shared by EVERY real `docker build -f
# web/Dockerfile` on this host, including a throwaway scratch/mutation-test
# build that has nothing to do with a real deploy. `scripts/deploy-devsystem-
# web.sh`'s own `flock` only serializes concurrent invocations of *itself* --
# it does nothing to protect this shared cache from an unrelated ad-hoc
# `docker build` racing it. Live-confirmed the real failure mode directly: two
# plain, sequential (not even concurrent) scratch `docker build`s for a
# mutation test served a binary that `strings`-checking proved was missing
# `duplicate_of_last_iteration` entirely -- a real feature already merged and
# deployed days earlier -- silently stale, no error, no warning. Any ad-hoc
# build of this Dockerfile for anything other than a real, intended deploy
# MUST pass `--no-cache`, full stop -- the speed this cache buys is not worth
# a silently-stale binary being mistaken for a true result, in a deploy or in
# an investigation.
RUN --mount=type=cache,target=/usr/local/cargo/registry \
    --mount=type=cache,target=/work/target \
    cargo build --release --manifest-path web/Cargo.toml --jobs 1 \
    && cargo build --release --manifest-path pipeline/Cargo.toml --jobs 1 --bin github_issue_channel_client --bin devsystem_document_extraction_client \
    && cp /work/target/release/devsystem-web /tmp/devsystem-web \
    && cp /work/target/release/github_issue_channel_client /tmp/github_issue_channel_client \
    && cp /work/target/release/devsystem_document_extraction_client /tmp/devsystem_document_extraction_client

# Real fix (2026-08-05): rust:1-slim above now tracks Debian 13 (trixie,
# glibc 2.41) upstream, not bookworm -- discovered the hard way when this
# stage was still `debian:bookworm-slim` (Debian 12, glibc 2.36) and the
# resulting binary refused to start at all: "GLIBC_2.39 not found". Runtime
# base has to track whatever Debian release the `rust:1-slim` builder tag
# currently resolves to, not a version pinned when this Dockerfile was first
# written.
# 2026-12-21: both stages pinned by tag@digest, builder and runtime on the same
# Debian release (trixie). The floating tags had frozen at their first pull on the
# build host (perl-base 5.40.1-6, CVE-2026-8376/-42496/-13221 CRITICAL). Bump both
# together, deliberately.
FROM debian:trixie-slim@sha256:faa19aad47c2bab02ff384beff2e98af8a452d6a089015a639b502e123d48979
RUN apt-get update && apt-get install -y --no-install-recommends ca-certificates && rm -rf /var/lib/apt/lists/*
WORKDIR /app
COPY --from=builder /tmp/devsystem-web /app/devsystem-web
COPY --from=builder /tmp/github_issue_channel_client /app/github_issue_channel_client
COPY --from=builder /tmp/devsystem_document_extraction_client /app/devsystem_document_extraction_client
COPY web/static /app/web/static
# Real gap found live 2026-08-07 (#382 goal doc §8): a shared BuildKit cache
# mount can serve a genuinely stale binary that still passes the deploy
# script's own narrow smoke test (one specific behavior) while missing an
# unrelated, real, already-committed feature. GIT_SHA (deploy-devsystem-
# web.sh's own `git rev-parse HEAD` at build time) baked in here lets a
# post-deploy check compare the RUNNING binary's own build source against
# the CURRENT real source directly -- see `version`'s own doc comment
# (web/src/main.rs) for the real endpoint that reports it. Defaults to
# "unknown" for a build that doesn't pass --build-arg (never fabricated).
ARG GIT_SHA=unknown
ENV DEVSYSTEM_GIT_SHA=$GIT_SHA
ENV DEVSYSTEM_STATIC_DIR=/app/web/static
ENV DEVSYSTEM_RUNS_DIR=/app/runs
# #48 slice 6: where approve_issue_proposal finds its own copy of the client
# subprocess, baked into this same image -- CT_AGENT_BIN (the real ct-agent
# binary, a different architecture-sensitive artifact this repo doesn't build)
# and the channel/key material are deliberately NOT set here: those are real,
# host-specific/secret values the operator supplies at `docker run` time (see
# scripts/github_issue_agent_serve_loop.sh's own doc comment for the matching
# handler-side contract), same as this image never bakes in DEVSYSTEM_GITHUB_TOKEN.
ENV ISSUE_CHANNEL_CLIENT_BIN=/app/github_issue_channel_client
# Same real reasoning as ISSUE_CHANNEL_CLIENT_BIN above -- only the binary
# path is baked in; CT_AGENT_BIN/CT_CHANNEL_BROKER/CT_CHANNEL_RELAY/the real
# grant+key material stay real, host-specific/secret values supplied at
# `docker run` time.
ENV DOCUMENT_EXTRACTION_CLIENT_BIN=/app/devsystem_document_extraction_client
EXPOSE 8790
CMD ["/app/devsystem-web"]
