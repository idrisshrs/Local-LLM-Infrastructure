# Local LLM Infrastructure

Personal lab and local test environment: a self-hosted stack to run open language models locally with Docker, Ollama and Open WebUI, plus an Ollama Modelfile that defines a custom technical assistant.

This is a learning project built on existing open models. It does not involve training a model, and it is not a production-grade MLOps setup.

## Stack

| Component | Role |
| --- | --- |
| Docker Compose | Reproducible deployment of the two services |
| Ollama | Local model inference, optionally on an NVIDIA GPU |
| Open WebUI | Browser interface to chat with the models (port 3000) |
| Ollama Modelfile | Base model, prompt template, system prompt and parameters of a custom assistant |

## Repository contents

```text
docker-compose.yaml          Ollama + Open WebUI services and persistent volumes
Idriss-Lab-Lead.Modelfile    Custom assistant (French technical helper)
CLI_REFERENCE.md             Basic Ollama commands
image.png                    Screenshot of the Open WebUI model picker (local models, including a custom one)
```

## Quick start

Requirements: Docker with Compose v2. For GPU inference, an NVIDIA GPU and the NVIDIA Container Toolkit (otherwise remove the `deploy` block from the Ollama service).

```bash
docker compose up -d
```

Open WebUI is then available at `http://localhost:3000`. In this `docker-compose.yaml`, both published ports are bound to `127.0.0.1`, so the services are not reachable from other machines. Ollama has no authentication: do not expose port 11434 on a network without a reverse proxy or firewall in front of it.

Pull a model into the Ollama container:

```bash
docker compose exec ollama ollama pull <model-name>
```

![Open WebUI model picker](image.png)

## Custom assistant

`Idriss-Lab-Lead.Modelfile` builds a local assistant on top of `dolphin-mixtral`:

- ChatML prompt template with matching stop tokens;
- French system prompt oriented toward explaining programming, Linux, networking and automation concepts, and analysing logs and errors in a local test environment;
- `temperature 0.3` and `num_ctx 8192` for fairly factual answers on a moderate context window.

Create and run it (the base model is large, about 47B parameters, so check the available disk space and memory first):

```bash
docker compose exec ollama ollama pull dolphin-mixtral:latest
docker cp Idriss-Lab-Lead.Modelfile "$(docker compose ps -q ollama)":/tmp/lab-lead.Modelfile
docker compose exec ollama ollama create idriss-lab-lead -f /tmp/lab-lead.Modelfile
docker compose exec ollama ollama run idriss-lab-lead
```

The new model then appears in Open WebUI. Other basic commands are listed in [CLI_REFERENCE.md](CLI_REFERENCE.md).

## Limits

- Images use the `latest` and `main` tags, so a future upgrade may change behaviour. Pin versions for a stable setup.
- Open WebUI creates its first administrator account on first visit. Do it right after the first start.
- Performance depends entirely on the available hardware and on the chosen model size.
