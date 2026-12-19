FROM node:26.15.0-bookworm-slim@sha256:4a5807762790d6e489c993634938788d597859e636be4c5219f4f3690119ba2f

ENV FIREFOX_BIN=/usr/bin/firefox-esr

RUN set -ex && \
    apt-get update && \
    apt-get install -y --no-install-recommends firefox-esr && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

WORKDIR /var/www/html/w

CMD ["npm", "run", "qunit"]