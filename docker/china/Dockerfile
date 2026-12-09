FROM docker.m.daocloud.io/library/python:3.12-slim-bookworm

# Use cu129 for hosts that require CUDA 12.9.
ARG PYTORCH_CUDA=cu130

# OpenMP runtime for inference.
RUN apt-get update && \
    apt-get install -y --no-install-recommends libgomp1 && \
    rm -rf /var/lib/apt/lists/*

# Drop Torch development files and Triton's static profiling libraries in the install layer.
RUN python3 -m pip install --no-cache-dir --index-url "https://download.pytorch.org/whl/${PYTORCH_CUDA}" \
    "torch==2.12.1+${PYTORCH_CUDA}" "torchvision==0.27.1+${PYTORCH_CUDA}" && \
    cd "$(python3 -c 'import sysconfig; print(sysconfig.get_path("platlib"))')" && \
    rm -rf torch/include torch/share/cmake torch/bin/protoc* triton/backends/nvidia/lib/cupti/*_static.a
RUN python3 -m pip install --no-cache-dir --index-url https://mirrors.aliyun.com/pypi/simple 'mineru[torch]>=4.0,<5'

ENV MINERU_MODEL_SMALL_BACKEND=torch

# Bundle only the Torch models needed by Basic. Pass --tier basic when running MinerU.
RUN mineru-kit models download --tier basic --small-backend torch -s modelscope && \
    rm -rf "$HOME/.cache"

# Use the bundled model files at runtime.
ENTRYPOINT ["/bin/bash", "-c", "export MINERU_MODEL_SOURCE=local && exec \"$@\"", "--"]
