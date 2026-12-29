# Self-hosted Hindsight stack (custom deployment)

This directory contains our self-hosted deployment of Hindsight on a single
host with one 6 GB NVIDIA GPU (GTX 1060). It is based on Hindsight 1.2.3 and is
meant as a companion to the upstream project, not a fork of its code: all
application code comes from upstream.

## What is here

- `docker-compose.yml` — API + PostgreSQL/pgvector, image built with the
  static-keys tenant extension, two named tenant keys, schema prefix `user`.
- `docker-compose.override.yml` — private GPU add-on: local cross-encoder
  reranker (`hindsight-rs-rerank-1`) served over HTTP, with a local CPU
  fallback (`HINDSIGHT_API_RERANKER_1_*`).
- `vendor/hindsight-static-keys-tenant/` — build context used for the API image
  (`nicola-hindsight-api:1.2.3-static-keys-tenant`), derived from the upstream
  extension of the same name at v1.2.3 with the base image pinned by digest.
- `initdb/01-vector.sql` — creates the `vector` extension.
- `systemd/ollama-cpu.service`, `systemd/ollama-embed-cpu.service` — two
  user-level Ollama instances, one for the generative LLM (port 11435), one
  for embeddings (port 11436). They share the system Ollama model store.
- `.env.example` — required variables (copy to `.env`, never commit it).

## Configuration choices

- LLM: `qwen3:4b-instruct-2507-q4_K_M`, context 8192.
- Embeddings: `qwen3-embedding:0.6b`, 1024 dimensions, max input 1024 tokens
  (re-embedded with `hindsight-admin reembed --schema user_nicola` and then
  `reembed --finish --schema user_nicola`).
- Reranker: local `hs-rerank-1` in a CUDA container, CPU fallback configured.
- Both Ollama instances are separate processes so the LLM can stay fully on
  GPU while the embedding model uses the remaining VRAM.
- Worker id is pinned with `hostname: nicola-hindsight-api` so stale
  serialization keys from a previous container do not block the queue.

## Bootstrap

1. Copy `.env.example` to `.env` and set strong random values for
   `HINDSIGHT_DB_PASSWORD`, `HINDSIGHT_API_KEY` and `HINDSIGHT_HERMES_API_KEY`.
2. `docker compose up -d --build` (loads the override automatically).
3. If changing embedding model/dimensions, run
   `docker compose run --rm --no-deps api /app/api/.venv/bin/hindsight-admin reembed --schema <schema>`
   with the NEW embedding settings, restart the API, then
   `hindsight-admin reembed --finish --schema <schema>`.

All secrets are supplied through the environment; nothing sensitive is stored
in this directory.
