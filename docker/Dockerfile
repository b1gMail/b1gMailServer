FROM ubuntu:jammy AS build-stage

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && \
  apt-get install -y build-essential git cmake autoconf libtool pkg-config \
  zlib1g-dev libncurses5-dev php-cli wget

RUN mkdir -p /buildenv/include

WORKDIR /src/buildenv

RUN wget https://github.com/openssl/openssl/releases/download/openssl-3.5.10/openssl-3.5.10.tar.gz
RUN tar xzf openssl-3.5.10.tar.gz
RUN cd openssl-3.5.10 && ./config --prefix=/buildenv --openssldir=/buildenv/usr/ssl --libdir=lib no-tests shared && make -j && make -j install && cd ..

RUN wget https://invisible-mirror.net/archives/dialog/dialog-1.3-20160828.tgz
RUN tar xzf dialog-1.3-20160828.tgz
RUN cd dialog-1.3-20160828 && ./configure --disable-widec --prefix=/buildenv && make -j && make install && cp dlg_config.h dialog.h /buildenv/include && cd ..

RUN wget https://dlm.mariadb.com/Connectors/c/connector-c-3.4.11/source/mariadb-connector-c-3.4.11-src.tar.gz
RUN tar xzf mariadb-connector-c-3.4.11-src.tar.gz
RUN cd mariadb-connector-c-3.4.11-src && mkdir build && cd build && cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/buildenv -DOPENSSL_ROOT_DIR=/buildenv .. && make -j && make install && cd ..

RUN wget http://ftp.cs.stanford.edu/pub/exim/pcre/pcre-8.45.tar.gz
RUN tar xzf pcre-8.45.tar.gz
RUN cd pcre-8.45 && ./configure --prefix=/buildenv --enable-shared --disable-static && make -j && make install && cd ..

COPY ./src /src/b1gmailserver
WORKDIR /src/b1gmailserver/build
RUN cmake -DCMAKE_INSTALL_PREFIX=/buildenv -DOPENSSL_ROOT_DIR=/buildenv -DCMAKE_BUILD_TYPE=Release .. && make -j && ldd ./b1gmailserver && make dist

FROM scratch AS export-stage
COPY --from=build-stage /src/b1gmailserver/build/dist/*.run /
