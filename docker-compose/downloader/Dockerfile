FROM alpine:3.24@sha256:f59abe656b692d901e184be3445e084786602108599d2a51d229c0f5a48c71bf

RUN apk add --no-cache bash ca-certificates coreutils curl grep sed bzip2 pigz

COPY download.sh /download.sh
RUN chmod +x /download.sh

ENTRYPOINT ["/bin/bash", "/download.sh"]
