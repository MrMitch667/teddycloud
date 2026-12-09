# Dev sandbox: Debian-based build and runtime, matching the Debian deployment environment.
# Builds the web frontend and TeddyCloud in one image for local feature testing.
FROM debian:trixie-slim AS buildenv

ARG NO_SANITIZERS=1

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        gcc protobuf-c-compiler libprotobuf-c-dev build-essential git zip curl \
        nodejs npm ca-certificates \
    && rm -rf /var/lib/apt/lists/*

COPY . /buildenv
WORKDIR /buildenv

RUN curl -f https://raw.githubusercontent.com/toniebox-reverse-engineering/tonies-json/release/tonies.json -o /buildenv/contrib/config/tonies.json || true
RUN curl -f https://raw.githubusercontent.com/toniebox-reverse-engineering/tonies-json/release/tonieboxes.json -o /buildenv/contrib/config/tonieboxes.json || true
RUN make web
RUN make zip NO_SANITIZERS=${NO_SANITIZERS}

FROM debian:trixie-slim
ARG TEDDYCLOUD_VERSION=unknown
LABEL org.opencontainers.image.version=$TEDDYCLOUD_VERSION
EXPOSE 80 443 8443

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        libubsan1 strace ffmpeg curl ca-certificates bash gosu libcap2-bin \
    && rm -rf /var/lib/apt/lists/* \
    && update-ca-certificates

RUN mkdir -p /teddycloud/certs/server \
    /teddycloud/certs/server_tb2 \
    /teddycloud/certs/client \
    /teddycloud/config \
    /teddycloud/data/content/default \
    /teddycloud/data/library \
    /teddycloud/data/firmware \
    /teddycloud/data/www/custom_img \
    /teddycloud/data/www/plugins \
    /teddycloud/data/cache \
    /tmp

RUN ln -s /teddycloud /etc/teddycloud

COPY --from=buildenv /buildenv/install/pre/certs/ /teddycloud/certs/
COPY --from=buildenv /buildenv/install/pre/data/www/ /teddycloud/data/www/
COPY --from=buildenv /buildenv/install/pre/*.sh /usr/local/bin/
COPY --from=buildenv /buildenv/install/pre/teddycloud /usr/local/bin/teddycloud
COPY --from=buildenv /buildenv/install/zip/release.zip /tmp/teddycloud.zip

# Match the production image: allow non-root users to bind privileged ports.
RUN setcap 'cap_net_bind_service=+ep' /usr/local/bin/teddycloud

VOLUME \
    "/teddycloud/data/content" \
    "/teddycloud/data/library" \
    "/teddycloud/data/firmware" \
    "/teddycloud/data/cache" \
    "/teddycloud/data/www/custom_img" \
    "/teddycloud/data/www/plugins" \
    "/teddycloud/certs" \
    "/teddycloud/config"

COPY docker/docker-entrypoint.sh /
RUN chmod +rx /docker-entrypoint.sh
ENTRYPOINT ["/docker-entrypoint.sh"]
