FROM dxflrs/garage:v2.3.0 AS garage

FROM alpine:3.22
COPY --from=garage /garage /usr/local/bin/garage
ENTRYPOINT ["/bin/sh", "/init/setup.sh"]
