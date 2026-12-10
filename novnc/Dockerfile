FROM alpine:3.24.3

ARG DISPLAY_WIDTH=1280
ARG DISPLAY_HEIGHT=1024
ARG NOVNC_PORT=8086

ENV DISPLAY_WIDTH=${DISPLAY_WIDTH} \
    DISPLAY_HEIGHT=${DISPLAY_HEIGHT} \
    NOVNC_PORT=${NOVNC_PORT} \
    HOME=/home/novnc \
    LANG=en_US.UTF-8 \
    LANGUAGE=en_US.UTF-8 \
    LC_ALL=C.UTF-8 \
    DISPLAY=:0.0

RUN set -ex && \
    apk add --no-cache \
        xfce4 \
        novnc \
        supervisor \
        x11vnc \
        xvfb && \
    rm -rf /var/cache/apk/* /tmp/* /var/tmp/* && \
    adduser -D novnc

COPY novnc/background.svg /usr/share/backgrounds/xfce/xfce-x.svg
COPY novnc/supervisord.conf /etc/supervisor/conf.d/supervisord.conf
COPY novnc/entrypoint.sh /app/entrypoint.sh

EXPOSE ${NOVNC_PORT}

USER novnc
# supervisord writes its log and pid file to the working directory
WORKDIR /home/novnc

CMD ["/app/entrypoint.sh"]