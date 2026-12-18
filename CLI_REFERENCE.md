# Local LLM CLI Reference

This file contains a few basic commands used while experimenting with Ollama locally.

## Run a local model

```bash
ollama run <model-name>
```

## Rebuild a model from a Modelfile

```bash
ollama rm <model-name>
ollama create <model-name> -f ./YourModel.Modelfile
```

## Model management

```bash
ollama pull <model-name>
ollama list
ollama rm <model-name>
```

## Interactive commands

```text
/bye
/?
/set parameter temperature 0.7
```

The exact model names and local paths depend on the machine running the lab and are intentionally not hard-coded in this public reference.
