FROM node:26.15.0-bookworm-slim@sha256:4a5807762790d6e489c993634938788d597859e636be4c5219f4f3690119ba2f

ENV NODE_PATH=/var/www/html/w/node_modules

COPY ./selenium/install-browser-for-puppeteer-core.js \
     ./selenium/install-browser-for-puppeteer-core.sh \
     ./selenium/install-chrome-dependencies.sh \
     /var/local/

# yq is pinned with a checksum, so a changed download fails the build. Keep its
# version in step with the yq image in quickstart's common/utility.sh
RUN set -ex && \
    apt-get update && \
    apt-get install -y --no-install-recommends curl unzip && \
    /var/local/install-chrome-dependencies.sh && \
    curl -fL https://github.com/mikefarah/yq/releases/download/v4.54.3/yq_linux_amd64 -o /usr/bin/yq && \
    echo "129534601871538efe0ba4c5e62a34fb1d5f469bcb975c4fddeb467d82974973  /usr/bin/yq" | sha256sum -c && \
    chmod +x /usr/bin/yq && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

# Downloads the browser when tests start. Installed here, at a version at least
# 7 days old, so that no tool is fetched at test time
RUN npm install -g --ignore-scripts --min-release-age=7 @puppeteer/browsers && \
    npm cache clean --force

WORKDIR /var/www/html/w

CMD ["tail", "-f", "/dev/null"]