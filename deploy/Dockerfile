

FROM python:3.10.8-slim

# --- OS deps ---
RUN apt-get update && apt-get install -y --no-install-recommends \
    curl ca-certificates git bash procps \
  && rm -rf /var/lib/apt/lists/*

# --- Install Ollama (official install script) ---
# README suggests: curl -fsSL https://ollama.com/install.sh | sh  :contentReference[oaicite:4]{index=4}
RUN curl -fsSL https://ollama.com/install.sh | sh

# --- App user ---
RUN useradd -m -u 10001 -s /bin/bash app

# --- Clone repo ---
WORKDIR /opt
RUN git clone https://github.com/broadinstitute/dig-local-llm.git

# --- Python deps for flask server ---
WORKDIR /opt/dig-local-llm/python-flask-server
RUN pip install --no-cache-dir --upgrade pip \
 && pip install --no-cache-dir flask requests gunicorn

# --- Make prodStart.txt container-friendly ---
# Original prodStart.txt hardcodes API_KEY and LLM_LOG_FILE and binds 0.0.0.0:$PORT  :contentReference[oaicite:5]{index=5}
# We adjust it so env vars can override, and logs go to /logs (bind-mounted).
RUN set -eux; \
  # remove duplicate LLM_LOG_FILE lines if present
  sed -i '/^export LLM_LOG_FILE=/d' prodStart.txt; \
  # replace fixed exports with defaults (still "runs prodStart.txt")
  sed -i "s/^export PORT=.*/export PORT=\\\${PORT:-8082}/" prodStart.txt; \
  sed -i "s/^export API_KEY=.*/export API_KEY=\\\${API_KEY:-change-me}/" prodStart.txt; \
  sed -i "s#^export OLLAMA_BASE_URL=.*#export OLLAMA_BASE_URL=\\\${OLLAMA_BASE_URL:-http://127.0.0.1:11434}#" prodStart.txt; \
  sed -i "s/^export OLLAMA_MODEL=.*/export OLLAMA_MODEL=\\\${OLLAMA_MODEL:-gemma2:2b}/" prodStart.txt; \
  # add our log file path
  printf '\nexport LLM_LOG_FILE=${LLM_LOG_FILE:-/logs/ollamaFlask.log}\n' >> prodStart.txt

# --- Ollama model storage ---
# Persist models if you mount /ollama
ENV OLLAMA_MODELS=/ollama
RUN mkdir -p /ollama /logs \
 && chown -R app:app /ollama /logs

# --- Pull model at build time ---
# We start ollama serve briefly to allow pulling the model.
RUN set -eux; \
  OLLAMA_HOST=127.0.0.1:11434 ollama serve > /tmp/ollama-build.log 2>&1 & \
  pid="$!"; \
  # wait for server
  for i in $(seq 1 40); do \
    curl -fsS http://127.0.0.1:11434/api/tags >/dev/null && break || true; \
    sleep 0.25; \
  done; \
  ollama pull gemma2:2b; \
  kill "$pid" || true; \
  wait "$pid" || true

# --- Entrypoint ---
# Start ollama serve in the background, then source prodStart.txt (as README instructs) :contentReference[oaicite:6]{index=6}
RUN cat > /entrypoint.sh <<'EOF'
#!/usr/bin/env bash
set -euo pipefail

mkdir -p /logs /ollama

# Start Ollama (listens inside container)
export OLLAMA_HOST="${OLLAMA_HOST:-0.0.0.0:11434}"
ollama serve > /logs/ollama-serve.log 2>&1 &
OLLAMA_PID=$!

# Wait until Ollama is responding
for i in $(seq 1 60); do
  if curl -fsS "http://127.0.0.1:11434/api/tags" >/dev/null 2>&1; then
    break
  fi
  sleep 0.25
done

# Ensure requested model exists (fast if already present)
: "${OLLAMA_MODEL:=gemma2:2b}"
ollama pull "${OLLAMA_MODEL}" >> /logs/ollama-pull.log 2>&1 || true

cd /opt/dig-local-llm/python-flask-server

# Run the prodStart script (it launches gunicorn with --log-file $LLM_LOG_FILE)  :contentReference[oaicite:7]{index=7}
. ./prodStart.txt

# If gunicorn exits, stop ollama
kill "${OLLAMA_PID}" >/dev/null 2>&1 || true
EOF
RUN chmod +x /entrypoint.sh

USER app

EXPOSE 8082 11434

VOLUME ["/logs", "/ollama"]

ENTRYPOINT ["/entrypoint.sh"]

