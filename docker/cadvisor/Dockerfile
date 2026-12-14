FROM ghcr-int-registry.lan.checkmk.net/google/cadvisor:v0.61.1 AS release
ARG GIT_HASH
RUN apk --no-cache upgrade --purge && \
    rm -rf /tmp/* && \
    rm -rf /var/cache/apk/*
RUN echo "${GIT_HASH}" > GIT_HASH.txt
