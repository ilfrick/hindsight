# Derived from the official Hindsight v1.2.3 static-keys tenant extension.
# Base is pinned to the exact deployed API image digest in Compose.
ARG HINDSIGHT_IMAGE=ghcr.io/vectorize-io/hindsight-api:1.2.3@sha256:d052b252b49de365b02d3000c9b63cf05e6e72cbb92d6a410d5126777169eb0b
FROM ${HINDSIGHT_IMAGE}
COPY hindsight_ext_static_keys_tenant /app/extensions/hindsight_ext_static_keys_tenant
ENV PYTHONPATH=/app/extensions
RUN /app/api/.venv/bin/python -c "import hindsight_ext_static_keys_tenant"
