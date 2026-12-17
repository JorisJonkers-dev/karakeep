FROM litestream/litestream:0.5.20@sha256:476fc859510fdf28362ba41919ac43e74d3a60ece4adba7db188d0e1f534587e AS litestream

FROM ghcr.io/karakeep-app/karakeep:0.36.0@sha256:a3f1385e1daab45a2d2c1b63a5d8bd0ed5764e3d6ecfb59b8ac0b5b4845a4ca5

COPY --from=litestream /usr/local/bin/litestream /usr/local/bin/litestream
COPY litestream.yml /etc/litestream.yml
COPY karakeep-start karakeep-serve /usr/local/bin/
USER 1000:1000
ENTRYPOINT ["/usr/local/bin/karakeep-start"]
