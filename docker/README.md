# Docker — model inside

The container image carries the engine, the Python server and the **model weights**
(`Cyber-Frost-35B-MLfix-v3.1.basalt`, 34.4 GB), so one command serves the model.

## Build

The build context must contain the model at `models/Cyber-Frost-35B-MLfix-v3.1.basalt`.
From the repository root:

```sh
mkdir -p models
ln /path/to/Cyber-Frost-35B-MLfix-v3.1.basalt models/Cyber-Frost-35B-MLfix-v3.1.basalt   # same fs, no copy
docker build -f docker/Dockerfile -t rhyolite-cyberfrost:latest .
```

> Note: the repo `.dockerignore` excludes `*.basalt`; in the build context remove that
> line so `models/` reaches the build.

The build is multi-stage: CUDA devel stage compiles `bin/rhyolite-protected` and builds
the Python venv; the runtime stage (CUDA runtime base) carries the binary, `serve/`,
`tools/`, `data/`, `kit/`, `profiles/` and the model file.

## Run

```sh
# docker (NVIDIA container runtime)
docker run --gpus all -p 8080:8080 rhyolite-cyberfrost:latest

# podman (NVIDIA CDI)
podman run --device nvidia.com/gpu=all -p 8080:8080 rhyolite-cyberfrost:latest
```

Serves an OpenAI-compatible API on `http://localhost:8080` with model alias
`Cyber-Frost-35B`:

```sh
curl http://localhost:8080/v1/chat/completions -H 'Content-Type: application/json' -d '{
  "model": "Cyber-Frost-35B",
  "messages": [{"role": "user", "content": "Say hello."}],
  "max_tokens": 32
}'
```

Requires an NVIDIA Blackwell GPU (sm_120), driver 580+, NVIDIA container toolkit / CDI.
