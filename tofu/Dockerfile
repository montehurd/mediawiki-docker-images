FROM ghcr.io/opentofu/opentofu:1.13.11-minimal@sha256:e7cb7de7e0da44750e7023987ce7a9792c32965a538d21427dce33015fdb607e AS tofu
FROM python:3.13.18-alpine3.25

ENV PROJECT_NAME=
ENV TF_DATA_DIR=.tofu-data
ENV TOFU_DATA_DIR=.tofu-data

COPY --from=tofu /usr/local/bin/tofu /usr/local/bin/tofu

COPY tofu/entrypoint.sh /workspace/
COPY tofu/reset /workspace/

RUN apk add --no-cache \
    bash \
    bind-tools \
    curl \
    git \
    gcc \
    python3-dev \
    musl-dev \
    linux-headers \
    && pip install python-openstackclient==10.7.0 \
    && apk del gcc python3-dev musl-dev linux-headers

WORKDIR /workspace
ENTRYPOINT ["/workspace/entrypoint.sh"]