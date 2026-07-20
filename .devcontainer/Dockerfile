FROM mcr.microsoft.com/devcontainers/universal:latest

# Install C++ toolchain + libraries
RUN apt-get update && apt-get install -y \
    build-essential \
    cmake \
    libssl-dev \
    libboost-all-dev \
    && rm -rf /var/lib/apt/lists/*

# .NET SDK is already included via devcontainer.json features
