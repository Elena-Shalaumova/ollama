FROM debian:bookworm-slim

ARG DEBIAN_FRONTEND=noninteractive

RUN apt-get update \
    && apt-get install -y --no-install-recommends curl ca-certificates bash \
    && rm -rf /var/lib/apt/lists/*

# Install only the Ollama client; skip starting the server because it runs in another container.
RUN curl -fsSL https://ollama.com/install.sh | OLLAMA_SKIP_START=1 sh

ENV OLLAMA_HOST=ollama:11434

ENTRYPOINT ["/bin/bash"]
CMD ["-l"]
