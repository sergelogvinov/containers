# syntax = docker/dockerfile:1.28
########################################
ARG APPVERSION=0.0.20250522
########################################

FROM alpine:3.25 AS pkg
LABEL org.opencontainers.image.description="Wireguard with utils" \
      org.opencontainers.image.licenses="MIT"

RUN apk --no-cache add wireguard-tools-wg wireguard-tools-wg-quick
COPY ["entrypoint.sh","/entrypoint.sh"]

EXPOSE 51820/udp
ENTRYPOINT ["/entrypoint.sh"]
