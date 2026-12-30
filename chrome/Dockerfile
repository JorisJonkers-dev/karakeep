FROM ghcr.io/karakeep-app/karakeep-chrome:release@sha256:5c6a96e0e37081912d11e5b1d3ba5be0b12be3e4d869604b54f0a1b24b75d91d

COPY chrome-start /usr/local/bin/chrome-start
ENV HOME=/tmp
USER 65534:65534
ENTRYPOINT ["/usr/local/bin/chrome-start"]
