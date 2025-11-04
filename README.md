# Ollama Docker Compose Setup

This project provides a Docker Compose workspace for running an [Ollama](https://ollama.com/) server and a dedicated terminal container that interacts with it. The structure is designed to make it easy to add new modules or services as additional containers in the future.

## Project structure

```
.
├── docker-compose.yml      # Compose file orchestrating all services
├── services/
│   └── cli/
│       └── Dockerfile      # Lightweight CLI container with the Ollama client
├── data/                   # (Created automatically) persistent Ollama models and configuration
├── .gitignore
└── README.md
```

## Services

- **ollama** – Runs the Ollama server (`ollama/ollama:latest`). The server exposes port `11434` for API access and persists downloaded models in the `./data` directory.
- **ollama-cli** – Provides an interactive Bash shell with the Ollama CLI pre-installed. It connects to the server using the `OLLAMA_HOST=ollama:11434` environment variable, letting you manage models and run prompts from the terminal.

Both services share the same volume so models downloaded by the server are immediately available in the CLI container.

## Usage

1. Build and start the services:

   ```bash
   docker compose up -d --build
   ```

2. Open a shell in the CLI container to manage Ollama:

   ```bash
   docker compose exec ollama-cli bash
   ```

3. Pull and run models from the shell. For example:

   ```bash
   ollama pull llama3
   ollama run llama3 "Hello from Docker!"
   ```

4. Stop the stack when you are done:

   ```bash
   docker compose down
   ```

## Adding new modules

To introduce new capabilities, create a new directory inside `services/` (or elsewhere) with its own Dockerfile and add a service entry to `docker-compose.yml`. Because Compose handles networking automatically, any new container can communicate with the Ollama server using the `ollama` hostname.

## Environment configuration

Configuration such as exposed ports or additional environment variables can be moved into a `.env` file if needed. An example `.env` file is not provided because no additional configuration is required by default.

## Android integration

Android applications can access the Ollama server through its REST API. When running locally, expose the server port (`11434`) to the host as shown in the Compose file. For deployment scenarios, ensure the server is reachable from your Android client, apply appropriate authentication, and consider reverse proxies or VPNs for secure connectivity.
