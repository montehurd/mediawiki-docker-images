FROM docker-registry.wikimedia.org/dev/trixie-php85-fpm:1.0.0-s9

COPY mediawiki/node-preparation.sh /var/local

# yq is pinned with a checksum, so a changed download fails the build. Keep its
# version in step with the yq image in quickstart's common/utility.sh
RUN set -ex && \
    apt-get update && \
    /var/local/node-preparation.sh ensure_node_major_version_installed 26 && \
    curl -fL https://github.com/mikefarah/yq/releases/download/v4.54.3/yq_linux_amd64 -o /usr/bin/yq && \
    echo "129534601871538efe0ba4c5e62a34fb1d5f469bcb975c4fddeb467d82974973  /usr/bin/yq" | sha256sum -c && \
    chmod +x /usr/bin/yq

# Precaution WMCS asked for after PHP2Shell
RUN printf 'session.upload_progress.enabled = Off\n' | \
    tee /etc/php/8.5/fpm/conf.d/99-no-upload-progress.ini \
        /etc/php/8.5/cli/conf.d/99-no-upload-progress.ini > /dev/null

WORKDIR /var/www/html/w