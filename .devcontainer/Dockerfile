FROM ubuntu:26.04 AS builder

ENV DEBIAN_FRONTEND=noninteractive
RUN apt update && apt install -y --no-install-recommends \
    ca-certificates \
    git \
    openssh-client \
    gnupg2 \
    build-essential \
    pkg-config \
    cmake \
    libgtest-dev \
    libgmock-dev \
    clang-tidy \
    valgrind \
    lcov \
    cloc \
    nlohmann-json3-dev \
    libxml2-dev \
    libyaml-cpp-dev \
    libtoml11-dev

RUN mkdir -p /src && \
    cd /src && \
    git clone --single-branch --branch 2.4.1 https://github.com/pboettch/json-schema-validator.git && \
    cd json-schema-validator && \
    cmake -B build  && \
    cmake --build build  && \
    cmake --build build --target install && \
    cd /  && \
    rm -rf /src

