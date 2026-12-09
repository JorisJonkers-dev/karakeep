FROM ghcr.io/karakeep-app/karakeep-chrome:release@sha256:c3c6c4c0ec25cc0a843bbf3bc92f51f6c4ba0bbf2bbcbef97854fc83cf88196d

COPY chrome-start /usr/local/bin/chrome-start
ENV HOME=/tmp
USER 65534:65534
ENTRYPOINT ["/usr/local/bin/chrome-start"]
