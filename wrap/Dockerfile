# Dependencies for mcp-wrap in charys117/nas-gitops (hash-locked
# requirements.txt: FastMCP). The wrapper script (wrap.py) and the skills stay
# in the cluster's ConfigMaps, next to the upstream server they wrap
# (apps/mcp/<server>), so changing them needs no rebuild.
FROM ghcr.io/astral-sh/uv:0.13.6-python3.12-trixie-slim@sha256:bf889bda77474aa50c351caf1538b855ef2b7a30add45f26ca50dcb6ade06402

ENV UV_NO_CACHE=1 \
    UV_PYTHON_DOWNLOADS=0 \
    PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

COPY requirements.txt /tmp/requirements.txt
RUN uv venv /opt/venv \
 && uv pip install --python /opt/venv/bin/python --require-hashes -r /tmp/requirements.txt \
 && rm /tmp/requirements.txt \
 && /opt/venv/bin/python -c "import fastmcp, fastmcp.skills.provider, fastmcp.server.providers.proxy, uvicorn"

USER 10001:10001
