dcraw.c can be found here: https://github.com/ncruces/dcraw/blob/master/dcraw.c

tested on arm64

```
FROM alpine:3.15

RUN apk --update --no-cache add \
  autoconf \
  build-base \
  wget \
  libjpeg \
  libtool \
  lcms2 \
  lcms2-dev \
  gcc \
  g++ \
  automake \
  unzip

# compile dcraw & jasper
RUN cd /opt \
  && wget https://github.com/erdc/jasper/archive/refs/heads/master.zip \
  && unzip master.zip \
  && cd jasper-master \
  && autoheader \
  && autoreconf -i \
  && ./configure --build=aarch64-unknown-linux-gnu \
  && make \
  && make install

COPY dcraw.c /usr/bin/dcraw.c
RUN cd /usr/bin && \
  gcc -o dcraw -O4 dcraw.c -lm -ljasper -ljpeg -llcms2
```