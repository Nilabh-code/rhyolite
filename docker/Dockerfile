# syntax=docker/dockerfile:1
#
# Rhyolite — NVFP4 inference engine for NVIDIA Blackwell (sm_120), model baked in.
#
# Build from the repository root (the build context must contain the model pack
# at models/<name>.basalt):
#   docker build -f docker/Dockerfile -t rhyolite-cyberfrost:latest .
# Run (NVIDIA container runtime / CDI):
#   docker run --gpus all -p 8080:8080 rhyolite-cyberfrost:latest
#   podman run --device nvidia.com/gpu=all -p 8080:8080 rhyolite-cyberfrost:latest
#
# The server listens on 0.0.0.0:8080, OpenAI-compatible, model alias
# "Cyber-Frost-35B". The engine is compiled in the build stage; the runtime
# stage carries the binary, the Python server + venv, the data tables and the
# model pack.

ARG CUDA_TAG=13.4.3
ARG MODEL_FILE=models/Cyber-Frost-35B-MLfix-v3.1.basalt

# ------------------------------------------------------------------ build stage
FROM docker.io/nvidia/cuda:${CUDA_TAG}-devel-ubuntu24.04 AS builder

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        ca-certificates cmake ninja-build python3 python3-venv \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /opt/rhyolite
# Copy the source only — the model pack is copied in the final stage alone.
COPY CMakeLists.txt requirements.txt LICENSE THIRD_PARTY_LICENSES /opt/rhyolite/
COPY cmake /opt/rhyolite/cmake
COPY include /opt/rhyolite/include
COPY src /opt/rhyolite/src
COPY serve /opt/rhyolite/serve
COPY tools /opt/rhyolite/tools
COPY kit /opt/rhyolite/kit
COPY data /opt/rhyolite/data
COPY profiles /opt/rhyolite/profiles

RUN ./kit/build.sh --sampler protected \
    && python3 -m venv .venv \
    && .venv/bin/pip install --no-cache-dir -r requirements.txt

# ----------------------------------------------------------------- final stage
FROM docker.io/nvidia/cuda:${CUDA_TAG}-runtime-ubuntu24.04

ARG MODEL_FILE=models/Cyber-Frost-35B-MLfix-v3.1.basalt

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        ca-certificates python3 util-linux \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /opt/rhyolite

COPY --from=builder /opt/rhyolite/.venv   /opt/rhyolite/.venv
COPY --from=builder /opt/rhyolite/bin     /opt/rhyolite/bin
COPY --from=builder /opt/rhyolite/serve   /opt/rhyolite/serve
COPY --from=builder /opt/rhyolite/tools   /opt/rhyolite/tools
COPY --from=builder /opt/rhyolite/data    /opt/rhyolite/data
COPY --from=builder /opt/rhyolite/kit     /opt/rhyolite/kit
COPY --from=builder /opt/rhyolite/profiles /opt/rhyolite/profiles
COPY --from=builder /opt/rhyolite/LICENSE /opt/rhyolite/LICENSE

# The model pack is baked into the image.
COPY ${MODEL_FILE} /models/Cyber-Frost-35B-MLfix-v3.1.basalt

ENV HOME=/root
EXPOSE 8080

ENTRYPOINT ["/opt/rhyolite/kit/rhyolite-serve.sh", \
            "--sampler", "protected", \
            "--model", "/models/Cyber-Frost-35B-MLfix-v3.1.basalt", \
            "--alias", "Cyber-Frost-35B", \
            "--host", "0.0.0.0", \
            "--port", "8080"]
