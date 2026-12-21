FROM ghcr.io/karakeep-app/karakeep-chrome:release@sha256:262d67285177e3cb00dd3746a5eb863330847f4826fb1888624396eeea6a78fc

COPY chrome-start /usr/local/bin/chrome-start
ENV HOME=/tmp
USER 65534:65534
ENTRYPOINT ["/usr/local/bin/chrome-start"]
